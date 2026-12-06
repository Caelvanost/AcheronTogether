# État actuel

Mise à jour : 2026-12-06. VERSION du dépôt : 0.4.0 (restructuration documentaire uniquement). Dernier comportement runtime : v0.3.4. Branche de travail distante : dev/mcm-v0.3.0 ; base avant documentation 4cb6ff586335 (2026-08-25). Vérifier git log et VERSION au début de la prochaine session. main est au bootstrap 5916acf634a2 à l'audit ; ne pas s'y baser.

## Dernières modifications significatives

- 0.3.1 : XMarker par EditorID, checkpoint post-load et cadence TX.
- 0.3.2 : timer solo-defeat configurable.
- 0.3.3 : lifecycle Papyrus sûr (reset natif et restauration différée).
- 0.3.4 : latch du party wipe pour corriger l'asymétrie P1/P2.
- 0.4.0 : mémoire persistante, procédures agents, documentation cohérente, registre de preuves et risques ; aucun changement de runtime/source. VERSION seule métadonnée de build modifiée.

## Fonctionnalités et niveau de preuve

| Fonctionnalité | État |
| --- | --- |
| Build complet 0.3.0 | Réussi selon utilisateur |
| Checkpoint / TP F7 0.3.1 | Confirmés par utilisateur |
| Solo F6/F7 0.3.2 | Tests solo confirmés par utilisateur |
| Wipe 0.3.3 | Partiellement fonctionnel, asymétrie observée |
| Latch wipe 0.3.4 | Implémenté, validation des deux ordres non confirmée |
| Acheron réel, rescue, true death/killmove | Implémentations présentes ; preuve complète manquante |
| MCM/INI, reconnect/mapping | Implémentés ; matrice complète de persistance et transitions à exécuter |
| Build 0.4.0 / tests de jeu | Non exécutés pendant cette restructuration |
| Tests automatisés/CI | Aucun détecté dans le dépôt audité |

## Travaux en attente / blocages

Dernier travail gameplay : validation de la v0.3.4 à deux clients ; aucun rapport post-correctif dans les échanges accessibles. Risques roster, dispatch asynchrone, marker et persistence listés dans [KNOWN_ISSUES](KNOWN_ISSUES.md). Aucun environnement Windows/Skyrim utilisable depuis cet audit distant ; état du working tree, mémoire locale de Codex, logs originaux et éventuels commits non poussés non observés. Ne pas confondre absence de preuve avec échec ou absence de modifications.

## Prochaines actions

1. Dans le clone local, vérifier status/diff et préserver les changements non commités. Fetch puis intégrer uniquement en fast-forward si possible.
2. Compiler 0.4.0, vérifier les cinq fichiers du ZIP, installer la même version sur deux clients.
3. Rejouer T11 puis T12, et T08/T10/T13 en non-régression. Conserver les logs expurgés des deux clients et résultats réels.
4. Si wipe OK, avancer vers les vrais états et la présence de party (T14–T16). Sinon diagnostiquer le latch et l'ordre des RX.
5. Mettre à jour STATUS/HANDOVER/TESTING/KNOWN_ISSUES après chaque test significatif.

Voir [HANDOVER](HANDOVER.md), [TESTING](TESTING.md), [ROADMAP](ROADMAP.md), [AUDIT](AUDIT.md).
