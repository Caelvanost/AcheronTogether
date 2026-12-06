# Exigences

Spécifications issues des demandes historiques et de l'état du projet, pas une promesse que tous les cas sont validés. Statuts d'exécution dans [TESTING](TESTING.md) et écarts dans [KNOWN_ISSUES](KNOWN_ISSUES.md).

| ID | Besoin et comportement attendu | Critère d'acceptation |
| --- | --- | --- |
| REQ-NET-01 | STRPM uniquement, canal acherontogether ; pas de UDP custom | TX/RX fiables et ordonnés, pas de transport parallèle, état re-synchronisé par heartbeat |
| REQ-NET-02 | Identité ConnectionID, ProxyResolver et FormID local | Aucun proxy appliqué au joueur local ; état reçu avant mapping appliqué après résolution |
| REQ-NET-03 | États Normal/Pacified/Defeated et Dead, AT2 ; AT1 reçu historiquement | Parser rejette payload invalide et révision obsolète ; AT1 implique dead=false |
| REQ-NET-04 | Distinguer les vrais membres actifs de la party | Un pair vivant empêche wipe/solo respawn ; join/leave/reconnect ne créent pas de faux wipe. Implémentation actuelle approximative (KI-006) |
| REQ-GAME-01 | Acheron reste responsable de la defeat/rescue/pacification | Transitions via API publique ; rescue réel contrôles restaurés, pas d'écriture directe de keyword |
| REQ-GAME-02 | Une défaite avec un autre joueur vivant n'entraîne pas de respawn | L'allié a le temps de secourir ; après >30 s pas de TP tant qu'un membre actif est connu |
| REQ-GAME-03 | True death individuelle (killmove/script possible) | Le joueur mort revient à son checkpoint, l'allié vivant reste en place ; absence de reload forcé non maîtrisé |
| REQ-GAME-04 | Tous les membres incapacitated (Defeated ou Dead) => wipe | Chaque client revient à son propre checkpoint après délai ; ordre P1/P2 indifférent |
| REQ-GAME-05 | Wipe constaté ne peut être annulé par Normal distant | Après latch, le premier TP ne supprime pas le second ; rétablissement local annule ; pas de double respawn |
| REQ-GAME-06 | Solo Defeated => récupération après délai réglable | 30 s par défaut (1–300), annulation si rétablissement, Dead ou arrivée d'un autre membre connu |
| REQ-GAME-07 | Gérer les conséquences Acheron en multijoueur | Désactiver lorsque des pairs sont connus, restaurer au retour solo/chargement sûr ; pas de dispatch dangereux |
| REQ-CP-01 | Checkpoint local post-load et à chaque vraie sauvegarde | Manuel, quicksave, autosave utilisent kSaveGame ; notification/log seulement après update réussi |
| REQ-CP-02 | Fallback intérieur, timer extérieur et demande MCM | Transition impliquant un intérieur : 2 s ; extérieur hors combat : 5 min par défaut ; bouton manuel |
| REQ-CP-03 | Ne pas écraser le checkpoint en état incapacitated | Aucune mise à jour Defeated/Dead ; aucun TP si pas de marker valide ; sauvegarde/chargement ne corrompt pas la session |
| REQ-UI-01 | MCM Checkpoints/Respawn/Debug et INI synchronisés | Les toggles/délais sont persistants ; l'INI seul est lisible ; IDs stables |
| REQ-UI-02 | F6/F7 et boutons debug isolent le pipeline | Simulations logiques, pas obligation de blessure réelle ; fin de respawn nettoie overrides ; hotkeys désactivables |
| REQ-TECH-01 | Game-thread et cycle de vie sûrs | Mutations via tâches SKSE, pas de dispatch VM pendant pré-load/teardown |
| REQ-TECH-02 | Cadence réseau raisonnable | Heartbeat/retry non forcé 5 s, pas de spam par tick en solo déconnecté |
| REQ-TECH-03 | Environnement cible et ZIP reproductible | Cible 1.6.1170/SKSE 2.2.6/STR 1.8.0 ; DLL, ESP, deux PEX, INI empaquetés avec VERSION |
| REQ-DOC-01 | Reprise sans mémoire interne | Un agent suit AGENTS/STATUS/HANDOVER et compile/teste à partir du dépôt ; provenance, lacunes et décisions documentées |
| REQ-DOC-02 | Préserver Git, confidentialité et changements locaux | Pas de force-push, pas de secrets, diff ciblé, publication selon consigne et versionnement systématique |

### Cas particuliers et limites de spécification

- Pacified seul n'est pas incapacitated. Les conséquences exactes des combinaisons Dead/Defeated et priorités de timers doivent être testées.
- Un joueur seul sur le serveur et un joueur sans connexion active sont tous deux traités comme solo si la table est vide dans le code actuel ; la volonté exprimée vise explicitement le cas seul dans la party. Hors serveur, l'impact des conséquences Acheron doit être vérifié avant de promettre le même comportement réel.
- Les délais sont exprimés en temps réel monotone (steady_clock), avec évaluation sur Tick ; ne pas garantir une précision à la milliseconde ni un temps de jeu décompté en pause.
- Comportements refusés : téléportation via FormID distant, reload non contrôlé comme mécanisme normal, dépendance au polling F5 pour les sauvegardes, wipe annulé par un pair ayant déjà respawn, modifications arbitraires du code pour la documentation.
- Aucune exigence confirmée de compatibilité hors environnement cible, de localisation supplémentaire ou de support d'une API de roster précise. Les suggestions sont dans [ROADMAP](ROADMAP.md).
