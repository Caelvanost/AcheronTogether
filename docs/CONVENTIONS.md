# Conventions

## Code

- C++23, MSVC /permissive- /W4 /utf-8, namespace AcheronTogether, PascalCase pour classes/méthodes, camelCase pour variables locales, underscore pour champs privés, constantes/enum préfixées k (style existant). Header .h, implémentation .cpp ; conserver l'organisation fonctionnelle.
- Préférer RAII, singleton de services déjà existants, références/handles RE valides, std::chrono::steady_clock pour timers, atomiques pour demandes inter-callback, mutex pour Snapshot/Settings.
- Ne pas déplacer de mutation du jeu dans un thread réseau/worker ; copier le payload nécessaire avant mise en file. Vérifier l'état de la VM et les références. Ne pas supposer une réussite d'un dispatch asynchrone.
- Journalisation spdlog/SKSE : ACHCFG (configuration), ACHMCM (bridge), ACHNET (états, TX/RX, mapping), ACHRESP (checkpoint/respawn), ACHDEBUG (simulation). Messages techniques anglais, utiles au diagnostic, pas de secrets ; éviter logs par tick en boucle d'échec.
- Les noms et IDs de l'interface native et du MCM sont stables. Ne pas réutiliser ou renuméroter un ID ; ajouter à la fin. L'UI existante et les scripts sont en anglais ; aucune traduction imposée à ce stade. Documentation nouvelle en français, conserver les identifiants techniques.
- Les changements touchant le protocole réseau, le cycle Papyrus ou les machines d'état demandent des tests ciblés et une ADR si l'architecture change.

## Git, version et documentation

- Branche active à vérifier ; main historique n'est pas la référence de développement actuelle. Utiliser des commits atomiques, messages de style existant feat:, fix:, docs:, chore:, config: avec description claire ; un sujet par commit quand possible. Éviter commits temporaires/parasites.
- VERSION est lu par CMake et build_release.bat. Bump patch (dernier nombre) pour bugfix/feature mineure ; bump minor (deuxième, patch=0) pour restructuration conséquente. Pas de publication release/tag automatique.
- Ne pas confondre VERSION avec version-string de manifest vcpkg ou GetVersion du script SkyUI ; ces deux métadonnées ont des rôles différents (écart vcpkg consigné KI-011). Mettre à jour la documentation à chaque tâche selon [AGENTS](../AGENTS.md).
- Préserver le travail local ; inspecter status, diff, historique et branche distante. Pas de force push, reset destructif, rebase d'historique publié ou merge main sans accord. Respecter la consigne permanente de publication de projet et vérifier le commit distant. Pour les opérations hors périmètre, demander autorisation.
- Ne versionner que sources, YAML, configuration modèle et documents pertinents ; exclure build, dist, logs, dumps, secrets et mémoires locales assistants. Ne pas publier des chemins locaux identifiants, tokens, saves ou logs bruts. Ne pas effacer l'historique existant pour retirer un fichier temporaire.
- Statuts de preuve : « confirmé dans le code », « rapport utilisateur », « testé avec version et résultat », « hypothèse », « non testé ». Un build réussi ne valide pas le gameplay. Une proposition de roadmap n'est pas une feature livrée.
