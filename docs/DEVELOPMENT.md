# Guide de développement

## Prérequis

Clone Git : https://github.com/Caelvanost/AcheronTogether.git. Au point d'audit le développement est sur dev/mcm-v0.3.0. Vérifier les branches et VERSION, ne pas partir de main par défaut.

Environnement historique : Windows 64 bits, Skyrim SE/AE 1.6.1170, SKSE64 2.2.6, STR 1.8.0, Acheron 1.11.x, STRPM 0.8.x avec ProxyResolver, SkyUI, Vortex. CommonLibSSE-NG flatrim 3.5.3 et Visual Studio 18 (2026)/MSVC 14.51 ont été mentionnés dans le contexte de build historique ; l'installation actuelle n'est pas accessible et ces versions ne sont pas garanties pour tout clone.

- CMake >= 3.24, toolchain MSVC C++23, vcpkg. [vcpkg.json](../vcpkg.json) requiert commonlibsse-ng-flatrim ; version concrète résolue à partir des baselines.
- [vcpkg-configuration.json](../vcpkg-configuration.json) : baseline builtin ef3a5a82e39424b7f5740c4576f027c3173767f4 ; registry colorglass (GitLab) baseline 9eae9f03f03e0ca96fce5031f44f4e64cd6debdc, familles CommonLibSSE-NG.
- Bethesda Papyrus Compiler et scripts source Skyrim + SkyUI installés dans Data/Source/Scripts, incluant TESV_Papyrus_Flags.flg et SKI_ConfigBase.psc. La compilation MCM ne peut pas fonctionner sans ces sources.
- Spriggit CLI 0.40.1, téléchargé depuis la release officielle si absent ; le script suppose Spriggit.CLI.exe directement dans le répertoire extrait. Ne pas modifier le pin sans vérifier la compatibilité des YAML.

## Reprendre un clone

~~~powershell
git clone https://github.com/Caelvanost/AcheronTogether.git
cd AcheronTogether
git fetch
git branch -a
git switch dev/mcm-v0.3.0
git status --short --branch
git log -5 --oneline
Get-Content VERSION
~~~

Si le clone existe déjà : git status, git diff, git diff --cached, vérifier non suivis. Préserver tout travail local. Ne pas automatiser stash/reset. Si branche propre et simple fast-forward, git pull --ff-only ; sinon examiner divergence avant d'intégrer. Ne jamais forcer un push.

## Configuration locale

Variables d'environnement optionnelles (adapter aux chemins réels) :

~~~powershell
$env:VCPKG_ROOT = "C:\dev\vcpkg"
$env:SKYRIM_ROOT = "C:\Games\Steam\steamapps\common\Skyrim Special Edition"
.\build_release.bat
~~~

Le script détecte vcpkg sous C:/dev/vcpkg, C:/vcpkg ou le dossier vcpkg du profil ; détecte Skyrim dans C:/Games/Steam/... et Program Files (x86)/Steam/... s'il y trouve PapyrusCompiler.exe. En cas d'installation ailleurs, fixer SKYRIM_ROOT. Utiliser l'environnement Visual Studio Developer PowerShell approprié si nécessaire.

## Build et empaquetage

[build_release.bat](../build_release.bat) effectue six étapes et retourne un code d'échec en cas d'erreur :
1. CMake configure Release avec le toolchain vcpkg.
2. CMake build --config Release ; CMake copie AcheronTogether.dll dans build/package/SKSE/Plugins.
3. Bethesda Papyrus compile AcheronTogetherNative.psc et AcheronTogetherMCM.psc en PEX dans build/package/Scripts.
4. Spriggit deserialize esp/ vers build/package/AcheronTogether.esp (pin 0.40.1).
5. Copie du modèle INI dans SKSE/Plugins.
6. Compress-Archive de build/package vers dist/AcheronTogether-v<VERSION>.zip.

Attention : le script supprime/recrée build/package et remplace l'archive de la version. Ne jamais y stocker du travail source. VERSION fixe à la fois métadonnées DLL et nom du ZIP. En cas de build CMake « up-to-date » sans DLL empaquetée après nettoyage du package, vérifier le POST_BUILD (KI-010).

Contrôler le contenu du ZIP et le code de sortie. Le build C++ seul peut être lancé via cmake --build build --config Release après configuration ; il ne valide pas les scripts, ESP ou ZIP. Pas de workflow CI ni test automatisé versionné à l'audit. Ne pas inventer de commande de tests CTest fonctionnelle.

## Installation / debug

Installer ZIP dans Vortex, activer AcheronTogether.esp, vérifier que les deux PEX, DLL et INI sont déployés sous Data ; même build sur les deux clients. Pour isoler le mod, désactiver BCBS/BCBS Respawn Patch et autres respawns concurrents lors des tests. Préserver une sauvegarde de test et la configuration INI personnalisée avant mise à jour. Lancer SKSE. Vérifier d'abord le MCM et le log Documents/My Games/Skyrim Special Edition/SKSE/AcheronTogether.log. Les logs sont recréés à chaque lancement ; sauvegarder les deux logs expurgés avant de relancer si besoin.

Préfixes : ACHCFG paramètres, ACHMCM natives, ACHNET STRPM READY/LOCAL/TX/RX/PROXY/APPLY, ACHRESP checkpoint/wipe/respawn, ACHDEBUG F6/F7. Vérifier la ligne de chargement vX.Y.Z sur chaque client. Si la DLL ne démarre pas, vérifier dépendances, SKSE/STRPM et log avant de diagnostiquer le MCM. Si les notifications sont absentes, vérifier ShowNotification et les logs du marker, pas seulement la sauvegarde. F6/F7 sont des simulations, jamais une preuve de véritable death.

## Publication

Suivre [AGENTS](../AGENTS.md) et [TESTING](TESTING.md). Le dépôt ne contient pas les binaires générés, et cette restructuration ne publie pas de release ZIP. En cas de corrections, vérifier VERSION, CHANGELOG, docs puis git diff --check, git status, commit et push dans le périmètre autorisé. Conserver les commandes, les versions résolues et résultats vérifiables dans TESTING/STATUS. Ne pas publier de secrets ni de logs bruts.
