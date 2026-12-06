# Registre des décisions (ADR)

Les dates reflètent les commits ou échanges historiques lorsqu'ils sont connus. Les raisons inconnues ne sont pas reconstruites fictivement. Les décisions actives sont à respecter ; une nouvelle ADR peut remplacer une décision sans l'effacer.

## ADR-001 — STRPM comme seul transport
- Date : 2026-08-20 ; statut : acceptée.
- Contexte/problème : synchroniser Acheron entre clients STR sans couplage direct au transport du jeu.
- Décision : canal acherontogether via STRPluginMessagingAPI, fiable/ordonné, heartbeat et ProxyResolver ; identité ConnectionID, FormID local seulement après résolution.
- Justification : préférence utilisateur pour consumers STRPM-only ; FormID non portable entre clients.
- Alternatives : UDP custom (écarté), FormID distant direct (écarté).
- Conséquences : dépendance à la DLL/API et à son mapping ; état en attente si proxy absent.
- Références : 108945d025e2 ; [STRPMClient.cpp](../src/STRPMClient.cpp), [STRPMApi.h](../src/STRPMApi.h).

## ADR-002 — Acheron conserve la gestion des états
- Date : 2026-08-20/21 ; statut : acceptée.
- Contexte : intégrer defeat/rescue sans répliquer toute la logique d'Acheron.
- Décision : lire les keywords nécessaires, demander les transitions via API Papyrus publique ; muter sur game thread.
- Justification : respecter le cycle Acheron, les contrôles et les événements associés.
- Alternatives : écrire directement les keywords / implémenter son propre bleedout (écartées).
- Conséquences : dispatch asynchrone et lecture d'état à vérifier ; F6 ne suffit pas à valider l'effet réel.
- Références : 108945d025e2, 14127b91b5cc ; [AcheronBridge.cpp](../src/AcheronBridge.cpp).

## ADR-003 — Checkpoint local et modèle Dead
- Date : 2026-08-21 ; statut : acceptée.
- Contexte : défaite et true death ont des sémantiques différentes.
- Décision : PlayerState inclut Dead, AT2 émis/AT1 accepté ; incapacité = Defeated ou Dead ; chaque client récupère son joueur via marker propre.
- Justification : rescue par allié, retour individuel ou collectif, FormID de marker non partagé.
- Alternatives : dépendance au checkpoint ESP BCBS ou reload de save (non retenus pour cette mécanique).
- Conséquences : chaque client évalue les états ; vrai décès et killmove à tester.
- Références : e9a785839084, 15ee459baa4a, 6ca7954c1ed4 ; [StateSync.cpp](../src/StateSync.cpp).

## ADR-004 — Suppression des conséquences Acheron en présence de pairs
- Date : 2026-08-21 ; statut : acceptée, précisée par ADR-009.
- Contexte : conséquences solo Acheron pouvant interférer avec le rescue/wipe.
- Décision : demander DisableConsequence(true) avec présence distante connue, restauration lorsque les états sont absents.
- Justification : favoriser la boucle de rescue multijoueur tout en préservant le solo Acheron.
- Alternatives : suppression permanente (écartée), laisser les conséquences toujours actives (non retenu).
- Conséquences : concurrence avec nouveau timer solo et restaurations à vérifier.
- Références : 14127b91b5cc, af8bcb8ecbba ; [StateSync.cpp](../src/StateSync.cpp).

## ADR-005 — Polling F5 pour le checkpoint
- Date : 2026-08-21 ; statut : remplacée par ADR-006.
- Contexte : créer un checkpoint lors d'une sauvegarde rapide.
- Décision historique : polling F5 avec worker. Justification initiale détaillée inconnue.
- Alternative retenue ensuite : événement réel de sauvegarde.
- Conséquences : événements manqués lors du quicksave ; ne couvre pas autosaves/manuelles.
- Références : v0.2.x, 6ca7954c1ed4 ; historique Git.

## ADR-006 — Checkpoints sur événements et MCM natif
- Date : 2026-08-25 ; statut : acceptée.
- Contexte : absence de notification F5 ; besoin de checkpoints à chaque vraie sauvegarde et paramètres ajustables.
- Décision : kSaveGame queue une demande consommée sur game thread, fallback intérieur 2 s, timer extérieur ; MCM via native bridge / INI, ESP Small produit à partir de Spriggit 0.40.1.
- Justification : indépendant du raccourci, couvre autosaves et le cas sans autosave ; versionner l'ESP sous forme de source textuelle.
- Alternatives : polling des touches (rejeté, ADR-005), logique gameplay dans le MCM (non retenue).
- Conséquences : dépendances Papyrus/SkyUI/Spriggit au packaging ; backend INI reste autonome vis-à-vis de l'ouverture du menu.
- Références : f8df4db6c991 ; [main.cpp](../src/main.cpp), [Settings.cpp](../src/Settings.cpp), [build_release.bat](../build_release.bat).

## ADR-007 — EditorID XMarker, post-load et cadence TX
- Date : 2026-08-25 ; statut : acceptée.
- Contexte : tous les triggers atteignaient UpdateCheckpoint mais lookup marker échouait ; TX en rafale hors serveur.
- Décision : LookupByEditorID<TESObjectSTAT>("XMarker"), suivi prêt après post-load/new-game, _lastSendAttempt limite le retry non forcé.
- Justification : supprimer le lookup erroné et le risque de checkpoint pendant le chargement ; limiter le spam.
- Alternative : garder 0x3B via LookupForm (rejetée par test).
- Conséquences : notifications/TP F7 confirmés par utilisateur ; toujours distinguer un marker absent d'un événement non reçu.
- Références : c72d3a9ddb96, b613f8fdb2d8, 8c866bef50b3 ; [StateSync.cpp](../src/StateSync.cpp).

## ADR-008 — Respawn après Defeat solo
- Date : 2026-08-25 ; statut : acceptée.
- Contexte : connecté seul, F6 ne déclenche aucun wipe ; besoin exprimé de récupération après ~30 s.
- Décision : chemin solo-defeat distinct, option et délai configurables (30 s par défaut), annulation si état normal, Dead ou présence distante connue.
- Justification : ne pas confondre solo et wipe de groupe ; garder true-death individuel et rescue multijoueur.
- Alternative : traiter un joueur seul comme wipe immédiatement (non retenue).
- Conséquences : comportement solo initial (pas de respawn Defeated) remplacé ; absence de roster autoritatif.
- Références : c1bce19189d5, f56bf6b5d93a, 34d73a336e87 ; [Settings.h](../src/Settings.h), [StateSync.cpp](../src/StateSync.cpp).

## ADR-009 — Ne pas dispatcher pendant le lifecycle VM dangereux
- Date : 2026-08-25 ; statut : acceptée.
- Contexte : kPreLoadGame et Stop peuvent coïncider avec la reconstruction/destruction de la VM.
- Décision : reset purement natif, restauration Acheron différée après kPostLoadGame via tâche SKSE ; pas de Papyrus à Stop.
- Justification : éviter un dispatch pendant une phase où la VM n'est pas sûre ; documentée dans les commentaires du correctif.
- Alternative : restauration directe dans ResetSession/Stop (remplacée).
- Conséquences : tester reload/new game/arrêt et rétablissement après mapping ; ne pas réintroduire l'appel à ces points.
- Références : a3bbddd91378 ; [StateSync.cpp](../src/StateSync.cpp).

## ADR-010 — Verrouillage de wipe
- Date : 2026-08-25 ; statut : acceptée, validation jeu en attente.
- Contexte : course des deux timers ; le premier respawn publiait Normal, annulant le second.
- Décision : latch à la première preuve locale de wipe ; conserver timer malgré Normal distant, annuler si le joueur local récupère ; reset au respawn/session.
- Justification : le wipe déjà constaté est acquis ; pas besoin de maintenir tous les joueurs KO jusqu'à chaque TP.
- Alternative : prédicat IsPartyWiped continu (rejeté par la reproduction P1/P2) ; protocole explicite de consensus (pas implémenté, option future si nécessaire).
- Conséquences : corrige la course observée si les deux clients ont latch ; effet du toggle après latch et du wipe jamais observé à tester.
- Références : c1d386cc0296 ; [StateSync.cpp](../src/StateSync.cpp), [TESTING](TESTING.md).

## ADR-011 — Mémoire documentaire portable
- Date : 2026-12-06 ; statut : acceptée (demande de restructuration).
- Contexte : reprise par un nouvel agent sans mémoire ChatGPT/Codex.
- Décision : AGENTS à la racine, index et documents spécialisés, mise à jour documentaire obligatoire, historique Git préservé ; code inchangé. Bump mineur 0.4.0 pour la structure documentaire, non nouvelle feature runtime.
- Justification : autonomie du dépôt et traçabilité, préférence de versionnement.
- Alternative : dépendre de l'historique interne ou copier les répertoires locaux d'assistants (rejetées).
- Conséquences : distinguer sources et validations ; ne pas importer secrets ni identités personnelles ; version de manifest vcpkg reste une dette non traitée.
- Références : [AGENTS](../AGENTS.md), [AUDIT](AUDIT.md), [STATUS](STATUS.md).
