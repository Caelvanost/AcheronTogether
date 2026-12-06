# AGENTS.md — Acheron Together

## Mission et règles impératives

Acheron Together est un plugin SKSE C++23 pour Skyrim SE/AE et Skyrim Together Reborn (STR). Il utilise Acheron pour les états de défaite, STRPluginMessagingAPI (STRPM) pour la synchronisation, et des checkpoints locaux pour les respawns. Ne pas réimplémenter Acheron ni introduire un transport réseau parallèle.

- Travailler sur la branche de développement effective, jamais supposer que main contient le code courant.
- Préserver les fichiers, les changements locaux et les fonctionnalités existantes. Pas de reset destructif, checkout forcé, réécriture de l'historique, push forcé, suppression ou déplacement sans justification.
- Respecter les exigences de [REQUIREMENTS](docs/REQUIREMENTS.md), les ADR de [DECISIONS](docs/DECISIONS.md) et les conventions de [CONVENTIONS](docs/CONVENTIONS.md).
- STRPM uniquement ; identité distante = ConnectionID, résolution des proxies par ProxyResolver. Ne jamais supposer que les FormID distants sont identiques aux FormID locaux.
- Mutations du jeu sur le game thread via SKSE TaskInterface. Ne pas appeler Papyrus pendant le teardown de la VM ou kPreLoadGame ; différer après restauration du jeu. Préserver les correctifs 0.3.3/0.3.4.
- Utiliser l'API publique d'Acheron pour les transitions ; ne pas manipuler ses keywords comme substitut à l'API.
- Le checkpoint est propre à chaque client ; ne pas l'actualiser quand le joueur est incapacitated. Le wipe déjà détecté ne doit pas être annulé par le Normal d'un joueur distant.
- Source de vérité de la version distribuée : VERSION. Correctif/ajout mineur : augmenter le dernier nombre ; changement structurel conséquent : augmenter le deuxième, remettre le dernier à zéro. Mettre à jour CHANGELOG et STATUS ; ne pas inventer de release ni de validation.
- Documenter en français ; identifiants, logs et interface existante en anglais. Distinguer comportement observé, comportement codé, spécification et hypothèse.
- Consigne permanente de projet : publier les modifications du dépôt correspondant sur la branche de travail. Hors de cette consigne, commit et push nécessitent l'autorisation explicite du propriétaire. Ne pas fusionner main, ouvrir de PR, publier une release/tag ni modifier l'historique sans autorisation spécifique. Vérifier la tête avant publication ; utiliser uniquement un fast-forward.
- Ne pas lire, copier ou committer aveuglément les répertoires .codex/.chatgpt, jetons, secrets, sauvegardes, logs personnels ou identifiants confidentiels. Ne transférer que les connaissances techniques pertinentes et expurgées.

## Début de session

1. Lire ce fichier.
2. Lire [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md), puis [INDEX](docs/INDEX.md).
3. Consulter les sections pertinentes : [MEMORY](docs/MEMORY.md), [ARCHITECTURE](docs/ARCHITECTURE.md), [DECISIONS](docs/DECISIONS.md), [KNOWN_ISSUES](docs/KNOWN_ISSUES.md), [REQUIREMENTS](docs/REQUIREMENTS.md), [TESTING](docs/TESTING.md).
4. Dans un clone local, exécuter git status --short --branch, git branch --show-current, git log -5 --oneline, git remote -v, git diff et git diff --cached ; relever aussi les fichiers non suivis. Si l'accès est uniquement distant, le déclarer et ne pas assimiler l'état distant au working tree.
5. Vérifier VERSION et l'état de la branche distante ; fetch avant d'intégrer, sans écraser un travail local. Examiner les contraintes et décisions avant toute modification.

## Pendant le développement

Limiter le diff à la tâche. Préserver le protocole AT2 et les identifiants MCM, sauf changement volontaire documenté. Chercher une preuve dans les sources, les logs ou les tests avant de conclure. Consigner les erreurs significatives, alternatives, décisions et risques de régression. Ne pas répéter une approche rejetée sans justification. Mettre à jour la documentation concernée au fil des changements.

## Compilation et validation

Sur Windows, à la racine du clone :

    .\build_release.bat

Voir [DEVELOPMENT](docs/DEVELOPMENT.md) pour VCPKG_ROOT, SKYRIM_ROOT, Visual Studio, Papyrus, SkyUI et Spriggit. Ne pas lancer un build si les fichiers locaux générés risquent d'être écrasés sans contrôle ; le script recrée build/package et l'archive de la version. Vérifier le ZIP dans dist/. La validation du jeu nécessite Skyrim/SKSE/STRPM/Acheron et, pour le wipe, deux clients de même version. Pas de suite automatisée repérée à l'audit initial ; suivre [TESTING](docs/TESTING.md).

## Fin de session

1. Examiner git diff, git diff --cached et git status ; vérifier l'absence de modifications non liées ou de secrets.
2. Exécuter les vérifications pertinentes possibles et noter séparément celles non exécutées.
3. Mettre à jour [STATUS](docs/STATUS.md) et [HANDOVER](docs/HANDOVER.md).
4. Compléter [MEMORY](docs/MEMORY.md) pour les connaissances durables, [DECISIONS](docs/DECISIONS.md) pour les décisions, [KNOWN_ISSUES](docs/KNOWN_ISSUES.md) pour les anomalies et [ROADMAP](docs/ROADMAP.md) si les priorités changent.
5. Mettre à jour REQUIREMENTS, ARCHITECTURE, DEVELOPMENT, TESTING, README et [CHANGELOG](CHANGELOG.md) selon le périmètre. Vérifier les liens.
6. Si publication autorisée par la consigne permanente, committer proprement, pousser sans force, vérifier le diff et la tête distante. Donner le bilan, les limites, la version, le commit et les prochaines actions. Ne jamais prétendre qu'un test a réussi ou qu'un push a eu lieu sans preuve.

La maintenance de la mémoire fait partie du développement, pas une tâche facultative. Pour reprendre après interruption : [HANDOVER](docs/HANDOVER.md).
