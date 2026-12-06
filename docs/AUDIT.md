# Audit initial de restructuration — 2026-12-06

## Périmètre et provenance

Audit préalable du dépôt Git distant https://github.com/Caelvanost/AcheronTogether.git, branche dev/mcm-v0.3.0, tête **4cb6ff5863356b7a34592e8b5888d44551229dc6**, VERSION=0.3.4, tree **51cdeb8ed3c472a58e396712dbba07d02914ebd1**. Chaîne de 42 commits accessible (20–25 août 2026) et arbre récursif non tronqué ; fichiers source, scripts, configurations, YAML, build et docs examinés via contenu distant, avec extraits ciblés pour les gros fichiers. L'historique accessible de conversation et le contexte de projet fournissent les exigences et rapports de tests anciens ; ces derniers ne valent pas réexécution. La présente restructuration ne touche pas aux sources fonctionnelles.

| Source | Disponible / limite |
| --- | --- |
| Dépôt distant, refs et historique de la branche | Oui, snapshot ci-dessus |
| Code C++/Papyrus, configs et build | Oui, lecture des fichiers au SHA |
| Docs README et RESPAWN-DESIGN existants | Oui, lecture avant modification |
| Conversations et contexte de projet accessibles | Oui, partiels ; jalons de développement et tests rapportés |
| Logs historiques originaux | Non réanalysés durant cette opération ; seuls rapports historiques exploités |
| Clone local, git status/diff/non suivis, branches non poussées | Non accessible ; état inconnu, à vérifier sur l'ordinateur |
| Mémoire locale Codex / autre compte / autres machines | Non accessible ; aucune importation ni revendication de complétude |
| Build Windows et jeu Skyrim | Non exécutables dans cet audit distant ; validation actuelle non réalisée |

## Arborescence et branches préalables

    AcheronTogether/
    ├── .gitignore
    ├── CMakeLists.txt
    ├── README.md
    ├── VERSION
    ├── build_release.bat
    ├── vcpkg.json
    ├── vcpkg-configuration.json
    ├── Source/Scripts/
    │   ├── AcheronTogetherMCM.psc
    │   └── AcheronTogetherNative.psc
    ├── config/AcheronTogether.ini
    ├── docs/RESPAWN-DESIGN.md
    ├── esp/
    │   ├── RecordData.yaml
    │   ├── spriggit-meta.json
    │   └── Quests/AcheronTogetherMCMQuest - 000800_AcheronTogether.esp.yaml
    └── src/
        ├── AcheronBridge.cpp / .h
        ├── PCH.h
        ├── Papyrus.cpp / .h
        ├── STRPMApi.h
        ├── STRPMClient.cpp / .h
        ├── Settings.cpp / .h
        ├── StateSync.cpp / .h
        └── main.cpp

Branches distantes constatées : main (5916acf634a2, bootstrap), dev/strpm-v0.1.0 (108945d025e2), dev/respawn-v0.2.0 (5d77fcf96cf7), dev/mcm-v0.3.0 (4cb6ff586335). Les précédentes sont historiques, ne pas les supprimer. Aucune suite de tests ni workflow CI repéré dans cet arbre ; build/ et dist/ ignorés, pas d'artefacts binaires suivis. Deux commits temporaires de staging/suppression à 0.3.1 et 0.3.4 n'ont pas laissé de fichier temporaire dans l'arbre d'audit ; garder l'historique, ne pas reproduire ces commits inutiles.

## Architecture, fonctionnalités et limites

Le C++ SKSE s'articule en StateSync, AcheronBridge, STRPMClient, Settings et Papyrus natif ; MCM hôte ESP et sources YAML ; build CMake + script Windows. Les fonctionnalités implémentées et la machine d'état sont décrites dans [ARCHITECTURE](ARCHITECTURE.md). Matrice preuves/couverture : [STATUS](STATUS.md), [TESTING](TESTING.md). Les fonctionnalités partiellement validées ou prévues sont distinguées dans [ROADMAP](ROADMAP.md). Les dépendances et baselines, environnement de compilation et déploiement sont documentés dans [DEVELOPMENT](DEVELOPMENT.md). Les conventions sont dans [CONVENTIONS](CONVENTIONS.md).

## Divergences et dette repérées avant modification

- README annonçait v0.3.2 et ZIP v0.3.2 alors que VERSION=0.3.4. Le README ne connaissait pas le latch ni la correction lifecycle.
- Ancien RESPAWN-DESIGN décrivait le wipe continu, absence de respawn solo et restauration à Stop, remplacés par 0.3.2/0.3.3/0.3.4. Conservé intégralement avec avertissement historique et liens vers l'état actuel.
- vcpkg.json version-string=0.1.0 : dette de métadonnée (pas la source de VERSION), volontairement conservée.
- Composition party approximative par _remoteStates, pas de roster autoritatif ; true death réelle/killmoves et rescue non validés ; risque de publication Normal prématurée après dispatch asynchrone, de marker runtime orphelin et de retry sans marker. Voir KI-006 à KI-016 dans [KNOWN_ISSUES](KNOWN_ISSUES.md). Ce sont des risques d'audit, pas des bugs reproduits.
- .gitignore couvrait déjà build/dist, IDE, presets locaux et *.log, mais pas .codex/.chatgpt, fichiers d'environnement ou dumps. Extension ciblée sans retirer les entrées existantes. Pas d'examen des secrets historiques exhaustif ; aucun import de mémoire brute ou de données personnelles.
- Aucun fichier source redondant justifiant déplacement/suppression. PCH et ABI locale ont un rôle précis ; ne pas les réorganiser pour la préférence documentaire.
- Pipeline complet dépend de Windows, MSVC, vcpkg, scripts Skyrim/SkyUI, Spriggit ; pas de test automatisé, pas de build exécuté ici. Risque build/package nettoyé avec cible CMake up-to-date.

## Résultat de la restructuration

Architecture cible [INDEX](INDEX.md) et [AGENTS](../AGENTS.md) ; ajout du présent audit pour conserver le point de départ. Le bump 0.4.0 reflète une réorganisation documentaire majeure, pas une modification gameplay ; seul VERSION parmi les métadonnées de build est mis à jour. Les fichiers techniques existants restent en place. Contrôle prévu avant publication : comparer tree et paths du commit à la base, vérifier les liens relatifs, conserver toutes les entrées techniques hors VERSION. Le résultat Git et les limites de vérification sont fournis dans le bilan de session ; ne pas interpréter ce contrôle comme un build ou un test de jeu. Aucun changement de l'état local d'un utilisateur n'est réalisé par cette opération distante.
