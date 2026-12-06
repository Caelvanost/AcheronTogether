# Tests et critères de publication

## Stratégie et preuves disponibles

Au point d'audit, aucun dossier de tests, target CTest, runner automatisé ou workflow CI n'est suivi dans Git. Les tests sont des scénarios manuels Windows/Skyrim et l'analyse de logs. La documentation ne transforme pas une revue statique en exécution. Le runtime de 0.4.0 est celui de 0.3.4, mais aucun build 0.4.0 n'a été exécuté dans le cadre de la restructuration.

| Version | Preuve accessible (historique utilisateur) | Résultat et limites |
| --- | --- | --- |
| 0.2.0 | Erreurs de compilation rapportées, correctifs Git | Échec initial arguments Papyrus et suffixe sv |
| 0.2.1 | Utilisateur « ça a build » | Build réussi, pas de preuve jeu |
| 0.2.2 | Notification F6/F7 mais pas d'effet visuel, F5 manqué | Debug/polling insuffisants |
| 0.3.0 | Utilisateur « ça a build » puis aucun Checkpoint updated | Build complet rapporté ; checkpoint KO ; diagnostic historique XMarker introuvable |
| 0.3.1 | Utilisateur confirme notification et TP F7 au dernier checkpoint | Checkpoint + simulation true death validés ; pas de preuve de vraie mort |
| 0.3.2 | Utilisateur « Les tests en solo ont fonctionné » | Solo F6 et F7 rapportés, timer 30 s selon analyse historique ; annulations/paramètres non exhaustifs |
| 0.3.3 | Utilisateur décrit les deux ordres du wipe | P1→P2 asymétrique, P2→P1 OK ; défaut observé, pas validation complète |
| 0.3.4 | c1d386cc0296 + lecture de la source | Latch implémenté, tests à deux clients non confirmés |
| 0.4.0 | Restructuration documentaire | Aucun nouveau test de jeu ni compilation |

Les logs des anciennes sessions ont été analysés dans les échanges précédents ; aucun log brut n'est intégré ni réputé réexécuté ici. Les tests sont à rejouer sur une version commune des deux clients.

## Préparation

- Sauvegarde de test sauvegardée hors du repo, dépendances installées, systèmes de respawn concurrents désactivés ; même DLL/ESP/PEX/INI sur P1/P2, vérifier version dans chaque log.
- MCM par défaut ou consigner les réglages réellement utilisés ; laisser notifications/debug activés. Pour les tests F6/F7, se placer loin d'un checkpoint fiable sans sauvegarder en chemin ni déclencher un fallback accidentel. Attendre la convergence STRPM et vérifier TX/RX/PROXY. Prendre deux logs distincts, timestamp/ordre des actions, résultat visuel et lignes ACHRESP.
- Pour chaque test consigner version, commit, environnement, préconditions, actions, résultat attendu, observé, preuve, statut (PASS/FAIL/BLOQUÉ/NON EXÉCUTÉ). Tous les tests de la version actuelle restent NON EXÉCUTÉS jusqu'à preuve.

## Matrice manuelle

| ID | Scénario | Attendu | Exigences |
| --- | --- | --- | --- |
| T01 | Build Release complet, vérifier 5 fichiers ZIP (DLL, ESP, 2 PEX, INI) | BUILD OK, nom conforme VERSION, installable | REQ-TECH-03 |
| T02 | Charger save, nouvelle partie, reload successifs | MCM et runtime actifs, post-load checkpoint, aucun crash VM | REQ-CP-01, REQ-TECH-01 |
| T03 | Save manuel, F5, autosave | ACHRESP save event queued puis CHECKPOINT reason=save | REQ-CP-01 |
| T04 | Entrer/sortir d'intérieur avec autosaves désactivées | cell-transition après ~2 s ; pas de double effet inattendu | REQ-CP-02 |
| T05 | Extérieur hors combat 5 min, puis combat ; intervalle réglé | outdoor-timer hors combat, pas en combat | REQ-CP-02 |
| T06 | Bouton manuel, notifications OFF puis ON | reason=manual ; log même sans HUD ; option persistante | REQ-CP-02, REQ-UI-01 |
| T07 | F7, déplacement vers checkpoint | Respawn debug-true-death ~1,5 s, override nettoyé, sans mort réelle | REQ-GAME-03, REQ-UI-02 |
| T08 | Solo connecté, F6, attendre 30 s | solo defeat detected, timeout reached, RESPAWN reason=solo-defeat ; pas de TP prématuré | REQ-GAME-06 |
| T09 | Solo vraie Defeat, rescue avant délai ; F7 pendant timer ; pair rejoint | Annulation selon état ; vraie mort prend relais solo ; pair actif bloque solo | REQ-GAME-06, REQ-GAME-01 |
| T10 | P1 F6, P2 vivant ; attendre >30 s | Pas de respawn ; état distant reçu, rescue possible en réel | REQ-GAME-02, REQ-NET-04 |
| T11 | P1 F6 puis P2 F6, checkpoints séparés | Les deux latch puis RESPAWN reason=party-wipe ; aucun second annulé par Normal du premier | REQ-GAME-04/05 |
| T12 | P2 F6 puis P1 F6, répétitions | Même résultat que T11 | REQ-GAME-04/05 |
| T13 | P1 F7, P2 vivant (puis inverse) | Seul joueur mort respawn, autre reste en place | REQ-GAME-03 |
| T14 | Dead + Defeated dans les deux ordres, deux Defeated réels | Wipe/récupération coordonnée selon délais ; pas de race, double respawn ou reload | REQ-GAME-03/04/05 |
| T15 | Vraie défaite, pacification, rescue en combat ; vraie mort/killmove/script dans save de test | API Acheron et état réel, contrôles et animation récupérés, true death au checkpoint | REQ-GAME-01/03 |
| T16 | Join/leave/reconnect, mapping tardif et changement de cellule, 3+ clients | Roster connu correct, états obsolètes nettoyés ; pas de faux solo/wipe | REQ-NET-02/04 |
| T17 | Déconnexion solo, observer TX | Échecs non forcés espacés de 5 s ; pas de boucle de log | REQ-TECH-02 |
| T18 | Désactiver chaque option MCM, changer plages, relancer ; désactiver PartyWipe avant/après latch | Comportement conforme, persistance ; après latch comportement à décider (KI-009) | REQ-UI-01 |
| T19 | Sauvegarder en incapacitated ; pas de checkpoint valide ; pause/chargement long | Pas d'écrasement ; échec contrôlé ; pas de spam ni crash | REQ-CP-03 |
| T20 | Arrêt du jeu/reload avec pairs, conséquences Acheron | Pas de dispatch VM au teardown/pre-load, conséquences restaurées lorsque prévu | REQ-GAME-07, REQ-TECH-01 |
| T21 | Validation réseau isolée AT1/AT2, révisions et payload malformé | Rejet invalide/ancien, AT1 accepté en alive, mapping local correct | REQ-NET-01/02/03 |

T11/T12 prioritaires pour le correctif v0.3.4. Refaire T08/T10/T13 pour non-régression. T15 est indispensable avant de déclarer les états Acheron réels ou les killmoves opérationnels.

### Logs attendus pour wipe

Sur chacun des deux clients :

    ACHNET LOCAL acheron=2 dead=0 revision=...
    ACHNET RX connection=... rev=... acheron=2 dead=0
    ACHRESP party wipe latched
    ACHRESP RESPAWN reason=party-wipe ...
    ACHRESP respawn dispatched successfully

Un ACHNET RX ... acheron=0 entre latch et respawn ne doit pas annuler le wipe. Le log ne prouve pas à lui seul la téléportation visuelle : vérifier le retour aux checkpoints distincts. Pour solo : ACHRESP solo defeat detected, solo defeat timeout reached, RESPAWN reason=solo-defeat. Pour F7 : reason=debug-true-death. Les messages exacts des versions précédentes peuvent différer.

## Avant publication d'une version stable

Build complet sur environnement cible et inspection archive ; tests T02–T20 applicables ; couverture des deux ordres et 3+ joueurs si annoncés ; absence de crash/reload intempestif/double respawn, settings persistants ; vérifier les changements Git et la doc. Si impossibilité, marquer développement expérimental, indiquer les tests manquants et ne pas déclarer la stabilité. L'ajout d'une suite pure C++ pour machine d'état/parser est une proposition dans [ROADMAP](ROADMAP.md).
