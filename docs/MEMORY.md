# Mémoire durable du projet

Dernière consolidation : 2026-12-06. Cette mémoire reconstitue les informations utiles de l'historique accessible, sans importer d'identifiants personnels ni de mémoire interne brute. Sources : conversations du projet AcheronTogether (20–25 août 2026), commits Git et code au point d'audit 4cb6ff586335. La mémoire locale de Codex et les autres échanges éventuellement non accessibles ne sont pas inclus. Les observations de jeu ci-dessous sont des rapports historiques utilisateur, non une nouvelle exécution.

## Origine et intention

Le projet cherche à faire fonctionner Acheron comme framework de défaite dans Skyrim Together Reborn, sans imposer aux clients un reload à chaque mort ni des conséquences solo incompatibles avec une partie multijoueur. La mécanique souhaitée : un allié actif peut secourir un joueur Defeated ; une vraie mort entraîne la récupération individuelle ; un wipe de tous les joueurs entraîne le retour de chacun à son propre checkpoint. Le travail partait de l'écosystème de mods Skyrim Together et du besoin auparavant couvert en partie par BCBS Respawn Patch. L'idée de rendre BCBS éventuellement inutile est une orientation, pas un remplacement validé. Pour les tests, désactiver les systèmes concurrents.

L'utilisateur veut une évolution incrémentale, du code publié dans le dépôt correspondant, des builds ZIP installables avec Vortex, des tests progressifs reproductibles et des changements de version explicites. Il privilégie STRPM comme couche de communication commune, pas de UDP ad hoc ; les consumers ne doivent pas dépendre du transport interne. L'architecture documentaire doit survivre au changement de compte, d'ordinateur et d'agent. Voir [AGENTS](../AGENTS.md).

## Jalons et enseignements

### v0.1.0 — états Acheron synchronisés

Le premier prototype synchronise Normal/Pacified/Defeated sur le canal acherontogether. Les ConnectionID distants identifient les pairs ; un FormID transmis par un client ne suffit jamais à identifier son proxy sur un autre. ProxyResolver établit le mapping local. Préserver la réception d'un état arrivé avant le mapping et le réappliquer quand le proxy devient disponible. Les changements de jeu passent par les tâches SKSE. L'approche retenue est l'API publique Papyrus Acheron (DefeatActor, RescueActor, PacifyActor, ReleaseActor, DisableConsequence), pas l'écriture directe des keywords.

Le code lit les keywords Acheron.esm 0x801 (Defeated) et 0x802 (Pacified) ; la fiabilité de la lecture effective sur les acteurs locaux/proxies reste à tester avec des états réels. La classe Papyrus externe est Acheron. La version d'Acheron ciblée historiquement est 1.11.x (1.11.2 mentionnée dans les échanges), non un verrouillage de version par le code. Acheron possède son propre cycle de défaite ; une vraie mort Skyrim peut contourner la défaite, notamment via killmove/script. Ne pas supposer que DefeatActor tue le joueur. Pas de commande console Acheron spécifique de type « acheron --help » établie dans les échanges.

### v0.2.x — gestion locale des checkpoints et du respawn

AT2 ajoute le flag dead. Le modèle d'incapacité est Defeated OU Dead, pas Pacified seul. Chaque client crée un XMarker runtime ; aucun ESP de checkpoint BCBS n'est nécessaire. L'objectif est de réutiliser STR pour la synchronisation du déplacement du joueur, sans ordonner à un autre client une téléportation vers un FormID de checkpoint étranger.

Le build v0.2.0 a échoué sur le forwarding de RE::MakeFunctionArguments : passer les arguments de DispatchStatic par valeur, puis std::move. Une deuxième erreur de code généré utilisait le suffixe sv : PCH doit fournir std::literals (et chrono_literals). Ces corrections v0.2.1 ont permis le build selon le retour utilisateur. Ne pas les retirer sans nouveau test.

v0.2.2 ajoute la notification et F6/F7. Les premières simulations affichaient la notification mais ne changeaient pas forcément l'état visuel/santé. Le polling de F5 toutes les 250 ms manquait des sauvegardes ; le besoin utilisateur était la capture des sauvegardes réelles, notamment autosaves à l'entrée d'un donjon.

### v0.3.0 — événement de sauvegarde et MCM

L'utilisateur demande que la sauvegarde, quelle qu'en soit l'origine, définisse le checkpoint. kSaveGame est la source retenue, non le raccourci F5. Le callback queue une demande atomique ; la mutation du marker est différée au Tick. Le fallback après transition intérieure (2 s) reste activé même si les autosaves sont désactivées. Un intervalle extérieur de 5 min hors combat et une notification sont configurables.

Le MCM SkyUI est une UI vers Settings en C++/INI, pas une deuxième source de vérité. Les IDs de réglage restent stables. ESP ESL-flagged de quête MCM uniquement, construit via Spriggit YAML versionné, pas un binaire ESP édité manuellement dans Git. F6/F7 deviennent des overrides logiques déterministes pour tester le pipeline ; F6 appelle aussi Acheron, mais la transition visible peut échouer indépendamment du test logique. F7 ne réduit pas la santé et ne provoque pas de mort réelle.

Le build v0.3.0 est annoncé réussi par l'utilisateur. En jeu, aucun Checkpoint updated. Les événements save/intérieur/MCM étaient observés d'après le diagnostic historique ; le lookup XMarker échouait (ACHRESP checkpoint XMarker 0000003B not found). Le retry TX hors serveur produisait aussi un spam.

### v0.3.1 — checkpoint réparé

Le lookup par EditorID XMarker avec TESObjectSTAT remplace le lookup hardcodé précédent ; ce n'était pas un problème de save event. kPostLoadGame/kNewGame active le suivi une fois le jeu chargé ; kPreLoadGame le désactive. Les envois échoués sont cadencés par _lastSendAttempt (5 s hors force). L'utilisateur confirme ensuite que Checkpoint updated apparaît et que F7 téléporte au dernier checkpoint. Cela ne valide pas une vraie mort/killmove.

### v0.3.2 — défaite solo

L'ancien IsPartyWiped retournait false lorsque la table distante était vide, ce qui excluait le respawn d'une Defeat solo même connecté seul au serveur. L'utilisateur veut le retour au checkpoint après environ 30 secondes si personne d'autre n'est dans la party. Le chemin solo-defeat distinct est ajouté avec option MCM/INI, délai 1–300 s, 30 par défaut. Une vraie mort ou un rétablissement local sort de ce chemin ; l'apparition d'un état distant annule le timer. Le critère actuel est la table _remoteStates vide, pas un roster STR fiable. L'utilisateur a confirmé les tests solo en v0.3.2 ; l'analyse historique du log mentionnait les timers solo et debug-true-death. Les logs originaux ne sont pas recopiés dans le dépôt.

### v0.3.3 — sécurité du cycle Papyrus

Le code précédent faisait des appels à Acheron au kPreLoadGame et à Stop, potentiellement pendant la reconstruction/destruction de la VM. Le correctif a3bbddd91378 conserve le reset natif et reporte la restauration au game thread après kPostLoadGame. L'utilisateur a annoncé le passage à v0.3.3 et le fonctionnement général multijoueur, avec une asymétrie de wipe décrite ci-dessous. Le symptôme exact ayant initialement motivé le changement de lifecycle n'est pas établi par une trace disponible ; ne pas inventer un crash confirmé.

### v0.3.4 — course sur le party wipe

Observation utilisateur : P1 Defeated puis P2 Defeated => P2 respawn mais pas P1 ; dans l'ordre inverse, les deux respawn. Le diagnostic historique comparait les deux logs et concluait que les deux clients détectaient le wipe, mais celui qui atteignait son timer en premier publiait Normal avant que l'autre n'exécute RespawnLocal. Le tick du second recalculait IsPartyWiped et annulait son timer. Décision : une fois tous les états connus incapacitants, latch _partyWipeObserved ; Normal distant ne l'annule plus, rétablissement LOCAL oui. Correction c1d386cc0296. Aucun retour utilisateur confirmant les deux permutations sous v0.3.4 n'est présent dans les échanges accessibles.

## Ne pas perdre ces nuances

- Le transport fiable/ordonné ne constitue pas un consensus simultané de wipe. Les deux clients peuvent avoir des timers décalés. La v0.3.4 couvre le cas où chacun a déjà constaté le wipe, pas toutes les pertes/délais de roster imaginables.
- Ne jamais qualifier les logs F6/F7 de preuve d'une défaite Acheron réelle, d'un rescue réel ou d'une mort réelle.
- Conséquences Acheron supprimées quand un pair est connu ; restaurées par les événements prévus (voir ARCHITECTURE), pas en destruction de VM. La compétition des conséquences solo avec le timer est à vérifier en vraie défaite.
- Les checkpoints sont des références runtime, non une persistance garantie entre saves ; le handle est oublié au reset et un checkpoint post-load est recréé.
- Le code peut compiler sans que le MCM, la résolution de form, les effets du VM ou les transitions en jeu soient corrects. Tester les étapes séparément.
- Les anciens documents de conception et README ne sont pas une preuve de l'implémentation actuelle ; contrôler VERSION, Git, les fichiers et les logs. Voir [DECISIONS](DECISIONS.md), [KNOWN_ISSUES](KNOWN_ISSUES.md) et [TESTING](TESTING.md).

## Informations manquantes à récupérer avec accord

État du clone local, modifications non commitées, mémoire locale Codex filtrée, logs originaux expurgés et résultats postérieurs au dernier échange, configurations exactes des deux clients, détails de la composition réelle de la party STR, versions installées actuelles, validations de vraie défaite/rescue/mort. Mettre à jour la mémoire seulement à partir de preuves accessibles ; ne pas importer le dossier d'un assistant.
