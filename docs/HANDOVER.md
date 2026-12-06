# Passation — démarrage sans contexte préalable

Le dépôt AcheronTogether est la source durable du projet. Au 2026-12-06, la restructuration documentaire 0.4.0 conserve le runtime v0.3.4. Dernière branche de développement auditée : dev/mcm-v0.3.0. Le fichier VERSION détermine le build ; ne pas partir de main (bootstrap historique). Les références de commits et résultats anciens sont dans [CHANGELOG](../CHANGELOG.md) et [MEMORY](MEMORY.md).

## À faire immédiatement

1. Lire [AGENTS](../AGENTS.md), [STATUS](STATUS.md), [INDEX](INDEX.md). Vérifier le clone local : status/diff/diff --cached/branche/log ; préserver les modifications existantes. L'audit précédent n'avait accès qu'au dépôt distant.
2. Consulter [REQUIREMENTS](REQUIREMENTS.md), [ARCHITECTURE](ARCHITECTURE.md), [DECISIONS](DECISIONS.md) et les problèmes pertinents avant de coder.
3. Installer/contrôler l'environnement dans [DEVELOPMENT](DEVELOPMENT.md) ; exécuter build_release.bat avec Skyrim/Papyrus/SkyUI, vcpkg et MSVC appropriés.
4. Tester à deux clients identiques selon [TESTING](TESTING.md).

## Contexte indispensable

Acheron fournit les états et API publiques ; STRPM synchronise PlayerState par ConnectionID et résout les proxies localement. Pas de transport custom. Le DLL utilise game-thread SKSE. Chaque client garde son XMarker runtime. F6/F7 sont des simulations ; un succès ne valide pas une vraie mort ou rescue. Le MCM est une couche UI qui persiste les paramètres via C++/INI.

Dernier bug : v0.3.3 P1 tombe puis P2, P2 respawn et P1 reste KO ; l'ordre inverse passe. Le premier client à respawn envoyait Normal et annulait le timer de l'autre. v0.3.4 c1d386cc0296 remplace la condition continue par _partyWipeObserved latched. Ne pas réintroduire la condition continue ou dispatcher Papyrus pendant kPreLoadGame/Stop. Le correctif n'a pas encore de validation postérieure disponible.

## Prochaine session de validation

- Sauvegarde et checkpoint fiable sur chaque client ; positions distinctes ; laisser la convergence STRPM.
- P1 F6 puis P2 F6, puis inverse (T11/T12). Chacun doit voir ACHRESP party wipe latched, RESPAWN reason=party-wipe, TP réel ; répéter avec délais et ordre décalés.
- P1 F6 seul avec P2 vivant (>30 s sans respawn), puis F7 individuel ; solo F6 à 30 s (T08/T10/T13).
- Si échec : comparer timestamps de ACHNET LOCAL/RX, latch, éventuel Normal distant, reset et RespawnLocal. Ne pas changer le protocole avant d'avoir établi le scénario. Si les tests passent, passer à vraie Defeat/rescue/killmove et roster/3+ joueurs.
- Ne pas déclarer stable ni publier de release/merge tant que les tests pertinents ne sont pas réalisés et l'autorisation obtenue.

## Ce qui peut manquer

Working tree local, modifications non poussées, mémoire locale Codex, versions installées aujourd'hui, journaux historiques bruts, validation v0.3.4. Demander uniquement les éléments nécessaires à la tâche, expurgés ; ne pas importer de fichiers d'authentification. Consulter [AUDIT](AUDIT.md) pour le périmètre initial.

Fin de tâche : actualiser STATUS et HANDOVER, preuves dans TESTING, connaissances dans MEMORY, décisions ADR, problèmes, changelog et roadmap. Respecter VERSION et la consigne permanente de publication sans force-push. Le futur agent n'a pas besoin de l'historique interne ChatGPT pour comprendre les invariants ci-dessus.
