# Architecture technique

Base analysée : v0.3.4, commit 4cb6ff586335 ; v0.4.0 documentaire, runtime inchangé. Les invariants attendus sont dans [REQUIREMENTS](REQUIREMENTS.md), les écarts dans [KNOWN_ISSUES](KNOWN_ISSUES.md).

## Organisation

| Chemin | Responsabilité |
| --- | --- |
| [src/main.cpp](../src/main.cpp) | SKSEPluginLoad, InitLogging, OnSKSEMessage, enregistrement Papyrus/SKSE |
| [src/StateSync.cpp](../src/StateSync.cpp) / [header](../src/StateSync.h) | Singleton, worker, Tick, checkpoint, états distants, debug, timers, RespawnLocal |
| [src/AcheronBridge.cpp](../src/AcheronBridge.cpp) / [header](../src/AcheronBridge.h) | Détection des keywords, API publique Acheron, PlayerState |
| [src/STRPMApi.h](../src/STRPMApi.h) | ABI C STRPM copiée côté consumer ; interface 2 / resolver 1 |
| [src/STRPMClient.cpp](../src/STRPMClient.cpp) / [header](../src/STRPMClient.h) | Chargement des exports, registerChannel, TX/RX, parser AT1/AT2, callbacks mapping |
| [src/Settings.cpp](../src/Settings.cpp) / [header](../src/Settings.h) | Singleton de configuration, mutex, INI et enum IDs |
| [src/Papyrus.cpp](../src/Papyrus.cpp) | RegisterFunctions, pont AcheronTogetherNative |
| [Source/Scripts/AcheronTogetherNative.psc](../Source/Scripts/AcheronTogetherNative.psc) | Déclarations Global Native |
| [Source/Scripts/AcheronTogetherMCM.psc](../Source/Scripts/AcheronTogetherMCM.psc) | SKI_ConfigBase, 3 pages, version de script 2 |
| [esp/RecordData.yaml](../esp/RecordData.yaml), [esp/spriggit-meta.json](../esp/spriggit-meta.json) | ESP Small/ESL, métadonnées Spriggit |
| [esp/Quests/](../esp/Quests/) | Quête StartGameEnabled / RunOnce, 000800:AcheronTogether.esp, script MCM et PlayerAlias forcé sur 000014:Skyrim.esm avec SKI_PlayerLoadGameAlias |
| [config/AcheronTogether.ini](../config/AcheronTogether.ini) | Configuration modèle empaquetée |
| [CMakeLists.txt](../CMakeLists.txt), [build_release.bat](../build_release.bat) | Build DLL et packaging complet |
| [src/PCH.h](../src/PCH.h) | CommonLib/SKSE, Windows, spdlog, includes et littéraux nécessaires |

## Composants et flux

~~~mermaid
flowchart TD
    SKSE[SKSE events and TaskInterface] --> S[StateSync Tick on game thread]
    M[SkyUI MCM] --> P[Papyrus native bridge]
    P --> C[Settings mutex and INI]
    P --> Q[Atomic requests]
    Q --> S
    C --> S
    S --> A[AcheronBridge]
    A --> VM[Public Acheron Papyrus API]
    A --> K[Read Acheron keywords]
    S --> X[Local PlayerCharacter and XMarker]
    S --> N[STRPMClient AT2 TX]
    N --> R[STRPM transport]
    R --> N
    N --> T[SKSE game-thread callback]
    T --> S
    S --> PR[ProxyResolver ConnectionID to FormID]
    PR --> A
~~~

### Cycle de vie

- SKSEPluginLoad initialise spdlog, SKSE, enregistre les natives et le listener.
- kDataLoaded : Settings::Load, StateSync::Start ; Initialize AcheronBridge et STRPMClient::Start doivent réussir. Sinon le runtime ne démarre pas. Une absence de serveur (transport non connecté) est différente d'une absence de DLL/API STRPM.
- Worker jthread cadence 250 ms, met Tick en file via SKSE TaskInterface ; Tick retourne si !_running ou !_gameReady.
- kPreLoadGame : ResetSession, reset natif du suivi local/distants, marker, flags et timers ; _gameReady=false. Pas de dispatch Papyrus.
- kPostLoadGame et kNewGame : OnGameLoaded, réinitialise suivi cellulaire, _gameReady=true ; met la restauration des conséquences Acheron en file après restauration de la VM. kNewGame appelle d'abord ResetSession.
- kSaveGame : si prêt et option active, OnGameSaved dépose kSave dans _checkpointRequest. MCM dépose kManual ; emplacement effectivement relevé dans Tick, non dans le callback.
- Stop : stop/join worker, désenregistrement STRPM, nettoyage natif ; ne pas dispatcher Papyrus quand la VM peut être en teardown.

### Synchronisation d'état et identité

PlayerState dans AcheronBridge.h : AcheronState {kNormal=0,kPacified=1,kDefeated=2}, bool dead ; IsIncapacitated = dead || kDefeated. StateSync::ReadLocalState combine AcheronBridge::ReadState, PlayerCharacter::IsDead et overrides de debug. AcheronBridge::Initialize résout keywords Acheron.esm 0x801/0x802. HasKeyword lit le BGSKeywordForm obtenu depuis la base de l'acteur ; à valider avec les vrais états.

STRPMClient charge STRPluginMessagingAPI.dll via GetModuleHandleW et les exports STR_QueryPluginMessagingInterface (version 2) / STR_QueryPluginMessagingProxyResolver (version 1). Canal acherontogether, target kAllPlayers, kMessageReliable | kMessageOrdered. Pas de transport direct UDP. Le protocole :

    AT2|<revision>|<acheron-state>|<dead>
    AT1|<revision>|<acheron-state>    (réception historique, dead=false)

Parser : chiffres non signés, état 0–2, dead 0–1, rejette payload invalide. Révision locale uint64 incrémentée si changement ; réception rejette une révision strictement inférieure à celle connue. Heartbeat 5 s ; _lastSendAttempt cadence les retries non forcés même si not-connected. TX forcé lors des changements, mapping et respawn. OnRemoteState stocke _remoteStates[ConnectionID] (RemoteState{state,revision}) puis ApplyRemote. Callback STRPM copie les données utiles et les remet au game thread par AddTask. ProxyResolver résout le ConnectionID vers le FormID local ; absence de proxy => état mémorisé et appliqué lors du mapping. Reject proxy null/joueur local. Dead distant n'est pas simulé via Acheron : STR conserve sa représentation de la mort. kRemoved/kCleared effacent les états correspondants.

Attention : _remoteStates est une table d'états reçus, pas un roster autoritatif ni un filtre explicite de la party. Un proxy ajouté avant le premier message n'insère pas forcément un état. Voir KI-006.

### Acheron

ApplyState compare l'état lu à la cible ; Normal => RescueActor(actor,true) si Defeated, sinon ReleaseActor ; Pacified => RescueActor(actor,false) si Defeated, sinon PacifyActor ; Defeated => DefeatActor. DispatchStaticCall("Acheron", ...) est une demande asynchrone, pas un accusé de réalisation. SetConsequenceDisabled(true) est demandé au premier état distant ou mapping ajouté/mis à jour ; false à la disparition des états, mapping cleared ou tâche post-load. Ne pas modifier directement les keywords pour commander une transition.

### Checkpoints

EnsureCheckpointMarker résout TESForm::LookupByEditorID<TESObjectSTAT>("XMarker"), crée une référence via player->PlaceObjectAtMe(xMarker,true), garde ObjectRefHandle. UpdateCheckpoint refuse si incapacitated ; marker->MoveTo(player), log ACHRESP CHECKPOINT et notification optionnelle. Les déclencheurs sont post-load, save, manual, cell-transition (2 s après transition impliquant un intérieur) et outdoor-timer (intervalle hors combat). Aucune sauvegarde de handle custom : reset session abandonne le handle ; création initiale après load. Risque d'orphelins persistants à auditer.

### Respawn et ordre d'évaluation

EvaluateRespawn lit un Snapshot de Settings, ignore les ticks pendant cooldown de 3 s. Enregistre le premier Dead ; puis évalue solo-defeat (option active, _remoteStates.empty, Defeated, non Dead), party-wipe, enfin true-death. Le chemin solo annule son timer dès que la condition cesse. IsPartyWiped exige local et tous les distants incapacitated, au moins un distant. À partir de v0.3.4, _partyWipeObserved est latched lorsque l'option et IsPartyWiped sont vrais ; _partyWipeObservedAt est conservé même si un distant devient Normal. Un rétablissement local annule le latch. RespawnLocal est appelé au délai. L'option PartyWipe n'est recontrôlée qu'à l'armement ; éteindre après l'armement ne désarme pas actuellement. True death attend le minimum et la fin du killmove, avec marge de sécurité +2 s. Un wipe échu peut prendre la priorité sur true death ; à tester pour les mélanges Dead/Defeated. Absence de marker => log/notification d'échec, pas de TP.

RespawnLocal : si IsDead réellement, Resurrect(false,true) ; demande Acheron Normal ; player->MoveTo(marker.get()) ; reset overrides et timers ; cooldown ; publie immédiatement PlayerState Normal/false. Attention à la nature asynchrone de la récupération Acheron. Les clients ne partagent ni marker ni coordonnées.

### Debug

F6/F7 lus via GetAsyncKeyState sur Tick (front montant, 250 ms). F6 force _debugDefeatOverride et demande DefeatActor ; F7 force _debugDeadOverride sans tuer. MCM queue les mêmes demandes atomiques. Les overrides sont supprimés au respawn ou reset. Le timer de rescue réel n'est pas testable par la seule simulation F6 si l'override reste actif.

## Paramètres et persistance

Chemin relatif Data/SKSE/Plugins/AcheronTogether.ini. Settings::Load, Snapshot, Get/SetBool, Get/SetFloat, ResetDefaults, SaveLocked ; mutex ; Win32 Get/WritePrivateProfile*. IDs partagés entre C++ et Papyrus : ne pas renuméroter.

| Type / ID | Section.clé | Défaut / plage |
| --- | --- | --- |
| bool 0 | Checkpoints.OnSave | true |
| bool 1 | Checkpoints.OnInteriorTransition | true |
| bool 2 | Checkpoints.PeriodicOutdoor | true |
| bool 3 | Checkpoints.InitialAfterLoad | true |
| bool 4 | Checkpoints.ShowNotification | true |
| bool 5 | Respawn.IndividualTrueDeath | true |
| bool 6 | Respawn.PartyWipe | true |
| bool 7 | Debug.EnableHotkeys | true |
| bool 8 | Respawn.SoloDefeat | true |
| float 0 | Checkpoints.OutdoorIntervalMinutes | 5 ; 1–60 min |
| float 1 | Respawn.TrueDeathDelaySeconds | 1,5 ; 0,25–10 s |
| float 2 | Respawn.PartyWipeDelaySeconds | 1,25 ; 0,25–10 s |
| float 3 | Respawn.SoloDefeatDelaySeconds | 30 ; 1–300 s |

API native AcheronTogetherNative : GetBool(Int), SetBool(Int,Bool), GetFloat(Int), SetFloat(Int,Float), ReloadSettings(), ResetDefaults(), RequestCheckpoint(), SimulateDefeat(), SimulateTrueDeath(). Les setters persistent immédiatement l'INI ; aucune donnée de checkpoint/party n'est enregistrée par ces réglages. Le MCM n'est pas nécessaire pour la lecture INI côté DLL, mais ses scripts exigent SkyUI.

## Points d'extension

Nouveaux réglages : ajouter IDs sans déplacer les anciens dans Settings.h, Load/Get/Set/SaveLocked dans Settings.cpp, modèle INI, page/handlers Papyrus et tests. Nouveau type de message : ADR, négociation/compatibilité et validation mixte avant changement de wire. Nouvelle condition de respawn : isoler une règle dans la machine d'état, préciser priorités, annulations, reset/cooldown et tests adverses. CMake/vcpkg et packaging : voir [DEVELOPMENT](DEVELOPMENT.md).
