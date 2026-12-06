# Changelog

Historique reconstitué à partir de la chaîne Git de dev/mcm-v0.3.0 et des échanges accessibles. Versions de développement, non assimilées à des releases publiques. Dates Git en UTC (2026-08-20/21/25). Les commits techniques de staging puis suppression sans effet net ne constituent pas des fonctionnalités. Les résultats d'exécution sont dans [TESTING](docs/TESTING.md).

## 0.4.0 — 2026-12-06

### Ajouts
- Mémoire autonome versionnée, instructions agents, index, ADR, spécifications, architecture, état, feuille de route, problèmes, guide de développement, tests et passation.
- Audit initial du dépôt distant et registre des preuves / lacunes.

### Modifications
- README aligné sur le comportement v0.3.4 ; ancien document RESPAWN-DESIGN conservé et identifié comme historique.
- .gitignore étendu aux mémoires locales d'assistants, fichiers d'environnement et dumps ; aucun contenu personnel importé.
- VERSION incrémentée au deuxième nombre pour la restructuration documentaire conséquente. Aucun changement de fonctionnalité, d'ABI, de protocole ou de sources de runtime.

## 0.3.4 — 2026-08-25

### Corrections
- Verrouillage du party wipe dès détection ; Normal d'un distant n'annule plus le timer local. Annulation si le joueur local récupère. Commit c1d386cc0296 ; bump 4cb6ff586335. Validation à deux clients non confirmée dans les sources accessibles.

## 0.3.3 — 2026-08-25

### Corrections
- Éviter les appels Papyrus lors du chargement/arrêt de la VM ; restaurer les conséquences Acheron via une tâche post-load. a3bbddd91378, c5a9738987c3.

## 0.3.2 — 2026-08-25

### Ajouts
- Respawn après Defeat solo ; délai 30 s par défaut (1–300 s), option MCM/INI, annulation lors du changement de condition.
- Timer distinct de true death et du wipe de groupe. 95b65b717170, f799c41b4ae6, e27e25e8b964, c1bce19189d5, f56bf6b5d93a, 34d73a336e87, 6195e02ac652, c13d319867aa.

## 0.3.1 — 2026-08-25

### Corrections
- XMarker résolu par EditorID plutôt que le lookup erroné via FormID 0x3B.
- Gating du worker après kPostLoadGame/kNewGame ; cadence des tentatives TX échouées limitée à 5 s hors changements forcés.
- c72d3a9ddb96, b613f8fdb2d8, 8c866bef50b3, 4ac043db38b3, db9e124e6df8.

## 0.3.0 — 2026-08-25

### Ajouts
- MCM SkyUI, pont natif Papyrus, INI, ESP léger généré à partir de YAML Spriggit 0.40.1 ; packaging DLL/PEX/ESP/INI.
- Checkpoint sur événement SKSE kSaveGame (manuel/quicksave/autosave), fallback intérieur et timer extérieur configurables ; simulation logique déterministe F6/F7.
- f8df4db6c991.

### Suppressions
- Polling F5 comme source de checkpoint, remplacé par l'événement réel de sauvegarde.

## 0.2.2 — 2026-08-25

### Ajouts
- Notification de checkpoint ; contrôles debug F6/F7. 36387af62223, f13f855ecfec, bf330b66ea71, 5d77fcf96cf7.

## 0.2.1 — 2026-08-21

### Corrections
- Arguments Papyrus passés par valeur (41fc169a5b93) ; activation des littéraux standard string_view dans PCH (5ee3d47).
- Bump 187796094577 ; documentation bea240c5de83.

## 0.2.0 — 2026-08-21

### Ajouts
- Modèle PlayerState incluant Dead, AT2, réception AT1, checkpoint XMarker runtime, true-death individuel, party wipe ; déclencheurs initiaux F5/intérieur/extérieur.
- Désactivation des conséquences Acheron avec des joueurs distants, restauration en solo.
- 36a68210ebbd, 568d44d7a79b, e9a785839084, 14127b91b5cc, bfb9af933098, 15ee459baa4a, 90a84d1a89e2, 6ca7954c1ed4, caaf924f64fd, af8bcb8ecbba.

## 0.1.0 — 2026-08-20

### Ajouts
- Synchronisation Normal/Pacified/Defeated via canal STRPM acherontogether, AT1, heartbeat, ProxyResolver, appels Acheron sur le game thread.
- 108945d025e2. Initialisation Git : 5916acf634a2.
