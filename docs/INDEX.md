# Index documentaire

Lire [AGENTS](../AGENTS.md) avant toute tâche. Cette documentation complète le code ; le code décrit ce qui est implémenté, les exigences ce qui est attendu. En cas de divergence, ouvrir/actualiser une entrée de KNOWN_ISSUES et ne pas masquer l'écart.

| Fichier | Rôle | Quand le consulter |
| --- | --- | --- |
| [README](../README.md) | Présentation, installation et usage | Première découverte, utilisateur |
| [AGENTS](../AGENTS.md) | Règles permanentes des agents | Toute session |
| [STATUS](STATUS.md) | État, preuves, version, blocages | Reprise et fin de tâche |
| [HANDOVER](HANDOVER.md) | Passation opérationnelle | Nouvelle session, nouvel agent |
| [MEMORY](MEMORY.md) | Connaissances historiques, pièges, contexte | Avant modification de comportement |
| [ARCHITECTURE](ARCHITECTURE.md) | Modules, flux, API, persistance | Implémentation, diagnostic |
| [DECISIONS](DECISIONS.md) | ADR et alternatives | Avant de rouvrir un choix technique |
| [REQUIREMENTS](REQUIREMENTS.md) | Spécifications et critères d'acceptation | Conception et validation |
| [KNOWN_ISSUES](KNOWN_ISSUES.md) | Défauts observés et risques hypothétiques | Triage et non-régression |
| [ROADMAP](ROADMAP.md) | Priorités, tâches et dépendances | Planification |
| [CONVENTIONS](CONVENTIONS.md) | Code, versions, Git, logs | Toute modification |
| [DEVELOPMENT](DEVELOPMENT.md) | Environnement et build | Installation, compilation, déploiement |
| [TESTING](TESTING.md) | Matrice et résultats de validation | Avant publication |
| [CHANGELOG](../CHANGELOG.md) | Historique des versions | Release, régression |
| [AUDIT](AUDIT.md) | Audit initial, sources et limites | Vérifier les faits de départ |
| [RESPAWN-DESIGN](RESPAWN-DESIGN.md) | Ancienne conception, conservée pour l'historique | Comprendre v0.2/v0.3.0, pas comme spécification actuelle |

## Règles de maintenance

Un fait durable va dans MEMORY ; une décision justifiée dans DECISIONS ; une divergence dans KNOWN_ISSUES ; une exigence stable dans REQUIREMENTS ; un résultat de test daté dans TESTING. STATUS/HANDOVER restent courts et reflètent la situation courante. Mettre à jour les renvois plutôt que recopier des passages. Référencer les commits (préfixe suffisant si unique), fichiers, symboles, version testée et source de preuve. Les incertitudes portent explicitement la mention « à vérifier », « hypothèse » ou « non disponible ».
