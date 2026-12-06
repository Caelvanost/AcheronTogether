# Feuille de route

Les besoins confirmés proviennent des demandes utilisateur ; les pistes d'ingénierie sont proposées, non autorisées comme modifications automatiques. Ne pas annoncer une feature avant implémentation et validation. Priorités révisables selon les résultats de [TESTING](TESTING.md).

| Priorité | Tâche | Origine / statut | Dépendances et critères |
| --- | --- | --- | --- |
| P0 | Restructuration mémoire autonome | Demandée ; réalisée documentaire 0.4.0 | AGENTS, index, mémoire, preuves, aucune modification gameplay ; vérifier passation et accès distant |
| P0 | Rejouer wipe dans les deux ordres | Demandée/dernier bug ; correctif 0.3.4 à valider | Même build, T11/T12 répétés, logs des deux clients et retours aux checkpoints |
| P0 | Non-régression solo/individual | Comportement demandé ; partiellement validé historiquement | T08/T10/T13, annulations, T02/T03 |
| P1 | Vrais états Acheron, rescue et true death/killmoves | Fonctionnalités attendues ; validation manquante | T14/T15/T20, absence reload/crash, contrôle et récupération réelle |
| P1 | Roster réel, join/leave, 3+ clients, latence | Besoin métier confirmé ; solution technique proposée | T16, API STRPM/party disponible, distinguer état inconnu de Normal/absent ; préserver STRPM-only |
| P1 | Wipe robuste au-delà de la course corrigée | Proposition conditionnelle | T11/T12/T14/T16, éventuel protocole de coordination/identifiant de wipe si latch local insuffisant ; ADR avant modification |
| P2 | Persistance, marker lifecycle et cooldown | Propositions après audit statique | KI-008/009/012/013/014, reproductions, tests ciblés ; clarifier toggle après latch |
| P2 | Tests automatisés C++ purs et parsing | Proposition | Extraire/tester logique sans dépendre de Skyrim ; cas réseau/timers/revisions, CI si environnement compatible |
| P2 | Build robuste et traçable | Proposition | T01 deux builds successifs, aligner métadonnées, versions résolues, checks d'archive ; aucune promesse CI Windows sans environnement |
| P3 | Préparation de version stable et éventuel retrait BCBS Respawn Patch | Orientation historique, pas décision de remplacement | Matrice de validation, compatibilités et documentation installation ; autorisation distincte pour release/merge |

Reporté/écarté : transport UDP custom, écriture directe des keywords Acheron comme mécanisme de transition, retour au polling F5, restructuration arbitraire des sources. Le support hors environnement cible, traduction MCM et distribution publique restent non spécifiés.
