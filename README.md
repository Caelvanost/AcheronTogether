# Acheron Together

Plugin expérimental SKSE / CommonLibSSE-NG pour Skyrim Special Edition / Anniversary Edition et Skyrim Together Reborn. Il ajoute une couche de synchronisation des états Acheron et de récupération locale des joueurs sans modifier le code d'Acheron ni celui de STR.

Version du dépôt : [VERSION](VERSION). La v0.4.0 réorganise la documentation et la mémoire du projet ; elle conserve le runtime de la v0.3.4. Historique : [CHANGELOG](CHANGELOG.md). La validation multijoueur du correctif de wipe reste à effectuer.

## Fonctionnalités

- États Acheron Normal, Pacified, Defeated et indicateur Skyrim Dead synchronisés via STRPluginMessagingAPI (STRPM) et ProxyResolver.
- Checkpoint invisible local, mis à jour à la suite d'une sauvegarde Skyrim, du chargement d'une partie, d'une transition impliquant un intérieur, d'un timer extérieur hors combat ou d'une demande MCM. Pas de checkpoint lorsque le joueur est Defeated ou Dead.
- Defeat solo : récupération au checkpoint après 30 s par défaut. Si un autre joueur connu est actif, une défaite simple n'entraîne pas de respawn de groupe.
- True death : respawn individuel après 1,5 s par défaut, avec traitement du killmove prévu dans le code.
- Party wipe : quand tous les joueurs connus sont incapacitated, chaque client récupère son joueur local après 1,25 s par défaut. Le wipe est verrouillé dès sa détection ; le Normal d'un autre client ne l'annule plus.
- MCM SkyUI et configuration INI ; outils de simulation F6/F7.

Les exigences, différences entre comportements attendus et implémentés, ainsi que l'état des validations sont dans [REQUIREMENTS](docs/REQUIREMENTS.md), [KNOWN_ISSUES](docs/KNOWN_ISSUES.md) et [TESTING](docs/TESTING.md). La table des joueurs connus n'est pas une API de roster autoritative de party STR.

## Prérequis et compatibilité

Cible historique de développement : Skyrim SE/AE 1.6.1170, SKSE64 2.2.6, Skyrim Together Reborn 1.8.0, STRPluginMessagingAPI 0.8.x avec ProxyResolver (interfaces ABI 2 et 1), Acheron 1.11.x, SkyUI. Ces versions sont les cibles de travail connues, pas une garantie de compatibilité générale. Aucun support VR, autre runtime ou autre version STR n'est établi.

## Installation et utilisation

1. Compiler le ZIP ou disposer d'un build compatible ; installer via Vortex et activer AcheronTogether.esp.
2. Installer les dépendances requises et lancer Skyrim via SKSE. En multijoueur, utiliser la même version sur chaque client.
3. Lors de la validation, désactiver BCBS/BCBS Respawn Patch ou tout système de respawn concurrent pour isoler Acheron Together.
4. Dans le MCM **Acheron Together**, vérifier les trois pages Checkpoints, Respawn et Debug.
5. Charger une sauvegarde, puis sauvegarder à un emplacement sûr. Si les notifications sont activées, un checkpoint réussi affiche Checkpoint updated.
6. F6 simule logiquement Defeated ; F7 simule logiquement Dead sans tuer le personnage. Les boutons MCM équivalents permettent les mêmes tests. Désactiver les hotkeys de debug en jeu normal si souhaité. La simulation ne prouve pas une défaite ou une mort réelle d'Acheron/Skyrim.

La configuration est lue et écrite dans Data/SKSE/Plugins/AcheronTogether.ini. Le fichier modèle est [config/AcheronTogether.ini](config/AcheronTogether.ini). Pour les valeurs, limites et identifiants, voir [ARCHITECTURE](docs/ARCHITECTURE.md).

## Compilation

Windows : CMake 3.24+, compilateur MSVC compatible C++23, vcpkg et sources Papyrus Skyrim/SkyUI. À la racine :

    .\build_release.bat

Le script configure CMake, compile la DLL et les deux scripts Papyrus, génère l'ESP ESL-flagged depuis les YAML Spriggit 0.40.1, copie l'INI, puis produit dist/AcheronTogether-v<VERSION>.zip.

Le ZIP contient AcheronTogether.esp, Scripts/AcheronTogetherNative.pex, Scripts/AcheronTogetherMCM.pex, SKSE/Plugins/AcheronTogether.dll et SKSE/Plugins/AcheronTogether.ini. Voir [DEVELOPMENT](docs/DEVELOPMENT.md) pour la procédure détaillée.

## Diagnostic

Log : Documents/My Games/Skyrim Special Edition/SKSE/AcheronTogether.log. Préfixes utiles : ACHCFG, ACHMCM, ACHNET, ACHRESP, ACHDEBUG. Après un wipe réussi, chaque client doit afficher ACHRESP party wipe latched puis ACHRESP RESPAWN reason=party-wipe. Ne pas partager les logs non expurgés publiquement.

## Documentation et contribution

Point d'entrée agents : [AGENTS.md](AGENTS.md). Navigation : [docs/INDEX.md](docs/INDEX.md). Reprise de travail : [STATUS](docs/STATUS.md), [HANDOVER](docs/HANDOVER.md), [DEVELOPMENT](docs/DEVELOPMENT.md), [TESTING](docs/TESTING.md). Historique et contexte durable : [MEMORY](docs/MEMORY.md), [DECISIONS](docs/DECISIONS.md), [CHANGELOG](CHANGELOG.md).

Le développement actif se trouvait sur dev/mcm-v0.3.0 lors de l'audit initial ; main n'était que le commit d'initialisation. Vérifier l'état réel des branches avant de travailler.
