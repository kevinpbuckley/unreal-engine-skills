# Recording and runtime — deep reference

Deep dive for [../SKILL.md](../SKILL.md). Covers recording a live MetaHuman subject with Take
Recorder (Live Link source vs Actor source, what assets result and where), baking recorded
data in Sequencer, Live Link presets for reproducible rigs, evaluation modes / buffering /
interpolation for latency control, Message Bus and UDP settings, and what works in a packaged
game. Grounded in UE 5.8.

---

## Take Recorder: two complementary sources

| Source | Class | Records | Result |
|---|---|---|---|
| **Live Link** | `UTakeRecorderLiveLinkSource` (`Engine/Plugins/Animation/LiveLink/Source/LiveLinkSequencer/Private/TakeRecorderSource/TakeRecorderLiveLinkSource.h`:49) | The subject's raw frames (every `PropertyValues` channel + metadata) as received | `UMovieSceneLiveLinkTrack` with a `UMovieSceneLiveLinkSection` in the take's Level Sequence; on playback it re-injects the data as a virtual Live Link subject so the same AnimBP plays it back |
| **Actor** | `UTakeRecorderActorSource` (`Engine/Plugins/VirtualProduction/Takes/Source/TakeRecorderSources/Public/TakeRecorderActorSource.h`:45) | The MetaHuman actor: transform, properties, and every skeletal mesh component's evaluated pose and curves via `UMovieSceneAnimationTrackRecorder` | `UAnimSequence` per skeletal mesh (Face and Body) + Skeletal Animation tracks binding them in the sequence |

Record **both** when you want editable raw curves *and* a portable AnimSequence. The Actor
source is what produces the AnimSequence; the Live Link source alone does not.

### UTakeRecorderLiveLinkSource

| Property | Line | Notes |
|---|---|---|
| `SubjectName` | :63 | The subject to record (by name, not key). |
| `bReduceKeys` | :59 | Key reduction on the recorded channels. |
| `bSaveSubjectSettings` | :67 | Store the subject's settings (role, pre-processors, MetaHuman calibration/smoothing) in the section so playback recreates them; the MetaHuman settings then run with `bIsLiveProcessing = false`. |
| `bUseSourceTimecode` | :74 | Stamp keys with the subject's `SceneTime` instead of engine time — use when the phone/camera is genlocked or you need to line up with external audio/video. |
| `bDiscardSamplesBeforeStart` | :78 | With source timecode, drop frames stamped before the take started. |
| `TrackRecorder` | :84 | The `UMovieSceneLiveLinkTrackRecorder` doing the work. |

The recorder (`LiveLinkSequencer/Public/MovieSceneLiveLinkTrackRecorder.h`:27) subscribes with
`ILiveLinkClient::RegisterForSubjectFrames` and keys every received frame (`OnFrameDataReceived`,
:62); `CreateTrack` (:49) makes a `UMovieSceneLiveLinkTrack` (`LiveLinkMovieScene/Public/MovieScene/MovieSceneLiveLinkTrack.h`:16)
whose `TrackRole` (:42) is the subject's role and a `UMovieSceneLiveLinkSection`
(`MovieSceneLiveLinkSection.h`:28) holding the `FLiveLinkSubjectPreset` (:85) and one float
channel per property. For a MetaHuman subject that is a Basic Role track with one channel per
raw control plus the head block.

The `LiveLinkSequencer` module is **`UncookedOnly`** (`LiveLink.uplugin`) — recording Live Link
is an editor / Live Link Hub feature. Playback of an existing Live Link track is in
`LiveLinkMovieScene` (`Runtime`), so a recorded take plays in a packaged game.

### UTakeRecorderActorSource

`Target` (:52, `TSoftObjectPtr<AActor>`), `RecordType` (:60, `ETakeRecorderActorRecordType`
Possessable / Spawnable / ProjectDefault, :34), `AddSourceForActor(Actor, Sources)` (:143),
`SetSourceActor` (:187). The animation recorder settings
(`TakeTrackRecorders/Public/TrackRecorders/MovieSceneAnimationTrackRecorderSettings.h`:16) decide
the AnimSequence name and folder: `AnimationAssetName` (:44), `AnimationSubDirectory` (:59),
`bRemoveRootAnimation` (:71), `InterpMode` / `TangentMode` (:63/:67). The recorder
(`MovieSceneAnimationTrackRecorder.h`:46) exposes `GetAnimSequence()` (:73).

For a MetaHuman this yields two AnimSequences (Face skeleton with the raw-control curves baked
as anim curves plus any head bone motion, and Body) — the Face one is the asset you hand to
Sequencer or gameplay and is directly compatible with the Face Control Board.

### Where takes land

`FTakeRecorderProjectParameters` (`TakeRecorder/Public/Recorder/TakeRecorderParameters.h`:74):
`RootTakeSaveDir` (:89), `TakeSaveDir` (:103, tokenised with `{slate}`, `{take}`, date/time
tokens), `SubSequenceDirectory` (:109), `bRecordSourcesIntoSubSequences` (:141),
`bRecordToPossessable` (:148). The Level Sequence is named from `UTakeMetaData` slate + take
number (`TakeMetaData.h`:215 `SetSlate`, :223 `SetTakeNumber`); AnimSequences go beside it under
`AnimationSubDirectory`. `FTakeRecorderUserParameters::bSaveRecordedAssets` (:62) controls
whether assets are saved to disk when the take stops.

### Driving a recording

Two API levels:

1. **Panel** — `UTakeRecorderBlueprintLibrary::OpenTakeRecorderPanel()`
   (`TakeRecorderBlueprintLibrary.h`:104) → `UTakeRecorderPanel` (`TakeRecorderPanel.h`:35):
   `ClearPendingTake` (:84), `GetSources` (:132), `GetTakeMetaData` (:104), `GetLevelSequence`
   (:90), `CanStartRecording(OutError)` (:152), `StartRecording` / `StopRecording` (:139/:146).
   Sources added to `GetSources()` are recorded exactly as if clicked in the UI.
2. **Headless** — `UTakeRecorderBlueprintLibrary::StartRecording(LevelSequence, Sources, MetaData, Parameters)`
   (:49) with `GetDefaultParameters()` (:56) and a `UTakeRecorderSources` you own
   (`TakesCore/Public/TakeRecorderSources.h`:55; `AddSource(Class)` :81, `RemoveSource` :89).
   Then `IsRecording` (:69), `GetActiveRecorder` (:76) → `UTakeRecorder::GetSequence()`
   (`TakeRecorder.h`:119) / `GetState()` (:128, `ETakeRecorderState` :38), `StopRecording`
   (:83), `CancelRecording` (:90). `UTakeRecorder::Initialize` (:150) is the C++ entry.

`FTakeRecorderParameters` (`TakeRecorderParameters.h`:185): `User`, `Project`, `HitchProtection`,
`TakeRecorderMode`, `StartFrame`, `bOpenSequencer` (:215 — set false for unattended capture).

### Baking in Sequencer

After recording with the Actor source there is nothing to bake: the Face AnimSequence is already
bone/curve data. If you only have a Live Link track, re-record with an Actor source while the
sequence plays (the Live Link section feeds a virtual subject during playback, so the AnimBP
animates the character), or bake through the Face Control Board: with the Face skeletal mesh's
default animating rig `Face_ControlBoard_CtrlRig` present, Sequencer's **Bake to Control Rig**
on the Face binding converts the animation track into Control Rig keys for hand editing, and
**Bake Animation Sequence** on the binding exports a new `UAnimSequence`. See
`ue-sequencer-and-cinematics` for the generic Sequencer baking API.

---

## Live Link presets

`ULiveLinkPreset` (`Engine/Plugins/Animation/LiveLink/Source/LiveLink/Public/LiveLinkPreset.h`:16)
stores `FLiveLinkSourcePreset[]` (GUID + instanced `ULiveLinkSourceSettings` + factory) and
`FLiveLinkSubjectPreset[]` (key, role, instanced subject settings, enabled;
`LiveLinkPresetTypes.h`:19/:36).

- `BuildFromClient()` (:67) — snapshot the current rig (e.g. a MetaHuman Video source with a
  calibrated, smoothed webcam subject) into an asset.
- `AddToClient(bRecreatePresets = true)` (:63) — synchronous, additive.
- `ApplyToClientLatent(...)` (:49) — removes everything then applies; latent because sources
  shut down asynchronously (`RequestSourceShutdown` polling, `ILiveLinkSource.h`:47).
- `ULiveLinkSettings::DefaultLiveLinkPreset` (`LiveLinkSettings.h`:97) — applied on editor start.

MetaHuman sources support presets explicitly: `UMetaHumanLocalLiveLinkSourceSettings::bIsPreset`
(`MetaHumanLocalLiveLinkSourceSettings.h`:34) tells the source it was restored, and the subject
settings' `MediaSourceCreateParams` (device name/URL/track/format) let it reopen the same camera;
the Live Link Face settings keep `ADDRESS:PORT` in `ConnectionString`
(`LiveLinkSourceSettings.h`:186) and reconnect automatically (`LiveLinkFaceSource.cpp`:104-112).
Calibration `NeutralFrame` and head neutrals are plain UPROPERTYs, so they persist too.

---

## Latency, buffering and interpolation

Per **source** (`ULiveLinkSourceSettings`, `LiveLinkSourceSettings.h`:162):

- `Mode` (:174, `ELiveLinkSourceMode` :41):
  - `Latest` — newest frame, no interpolation; lowest latency, can stutter if the solver rate
    beats the render rate unevenly.
  - `EngineTime` (default) — evaluate at engine time minus `BufferSettings.EngineTimeOffset`
    (:75), interpolating between buffered frames with the subject's interpolation processor.
    Smoothest for a webcam solver running at a different rate than the game.
  - `Timecode` — evaluate at the engine timecode provider's time; requires the source to stamp
    `SceneTime` (the local sources do when a timecode provider exists, `ETimeSource::System`
    vs `Media`) and the engine to have a timecode provider. Use with genlocked multi-source
    capture.
- `BufferSettings` (`FLiveLinkSourceBufferManagementSettings`, :61): `MaxNumberOfFrameToBuffered`
  (:138, default 10; `ULiveLinkDefaultSourceSettings::DefaultSourceFrameBufferSize` :32 = 64 is
  the config default), `EngineTimeOffset` (:75), `LatestOffset` (:134), `TimecodeFrameOffset`
  (:126), `bValidEngineTimeEnabled` / `ValidEngineTime` (:67/:71, drop stale frames),
  `bUseTimecodeSmoothLatest` (:106), `bGenerateSubFrame` / `SourceTimecodeFrameRate` (:94/:114).
- `ParentSubject` (:199, "Sync Subject") — rebroadcast/evaluate only when another subject ticks.

Per **subject** (`ULiveLinkSubjectSettings`): `InterpolationProcessor` (:84). MetaHuman
subjects get `ULiveLinkBasicFrameInterpolationProcessor`
(`LiveLink/Public/InterpolationProcessor/LiveLinkBasicFrameInterpolateProcessor.h`:16) whose
`bInterpolatePropertyValues` (:55) linearly blends curves between frames; interpolation never
crosses the newest sample (`FLiveLinkInterpolationInfo::bOverflowDetected`,
`LiveLinkFrameInterpolationProcessor.h`:37). Project defaults per role live in
`ULiveLinkSettings::DefaultRoleSettings` (`LiveLinkSettings.h`:85, `FLiveLinkRoleProjectSetting`
:28 — settings class, interpolation processor, pre-processors).

Practical latency budget for a webcam MetaHuman subject: solver `ProcessingRate` (watch
`UMetaHumanLocalLiveLinkSubjectSettings::ProcessingRate`, dropped frames in `Dropped`) +
smoothing window (`RollingAverageFrame`) + `EngineTimeOffset`. Start with `EngineTime`,
`EngineTimeOffset = 0`, buffer 10, `DefaultSmoothing`; raise the offset only if curves stutter.
Audio subjects add `Lookahead` (80–240 ms) on top.

---

## Message Bus, UDP and the network

Live Link between machines (Live Link Hub → editor, UE → UE) runs over Unreal Message Bus /
UDP Messaging:

- Provider side: `LiveLinkMessageBusFramework` (`Engine/Source/Runtime/LiveLinkMessageBusFramework/Public/LiveLinkProvider.h` —
  `ILiveLinkProvider::UpdateSubjectStaticData/UpdateSubjectFrameData`). This is how Live Link
  Hub and third-party apps publish.
- Consumer side: `ULiveLinkMessageBusSourceFactory` (`LiveLink/Public/LiveLinkMessageBusSourceFactory.h`:16)
  with `ULiveLinkMessageBusSourceSettings` (`LiveLinkMessageBusSourceSettings.h`:20):
  `bEnableFrameResequencing` (:30), `ResequencerMaxBufferSize` (:34), `ResequencerMaxWaitTimeSeconds`
  (:38) — reorder UDP frames that arrive out of order. Discovery: `ULiveLinkMessageBusFinder`
  (`LiveLinkMessageBusFinder.h`:84) → `GetAvailableProviders` (:99) → `ConnectToProvider` (:108);
  `ULiveLinkSettings::MessageBusPingRequestFrequency`, `MessageBusHeartbeatFrequency`,
  `MessageBusHeartbeatTimeout`, `MessageBusTimeBeforeRemovingInactiveSource`
  (`LiveLinkSettings.h`:119-131), `DefaultMessageBusSourceMode` (:115).
- Transport: `UUdpMessagingSettings` (`Engine/Plugins/Messaging/UdpMessaging/Source/UdpMessaging/Public/Shared/UdpMessagingSettings.h`)
  `UnicastEndpoint` (:141) and `MulticastEndpoint` (:151); packaged builds need the transport
  enabled, and the header documents the `-UDPMESSAGING_TRANSPORT_UNICAST=` /
  `-UDPMESSAGING_TRANSPORT_MULTICAST=` command-line overrides.

The MetaHuman local sources do **not** use Message Bus — they run in-process. Live Link Face
uses its own TCP control + UDP stream (ports in `live-link-sources.md`), and multicast
`239.255.137.139:27838` only for discovery. On corporate Wi-Fi that blocks multicast, type the
phone's IP; the stream itself is unicast.

---

## Packaged game considerations

- Modules: `MetaHumanLiveLinkSource`, `LiveLinkFaceSource`, `LiveLinkFaceDiscovery`,
  `MetaHumanLocalLiveLinkSource` are **Runtime** (`MetaHumanLiveLink.uplugin`), as are
  `LiveLink`, `LiveLinkComponents`, `LiveLinkMovieScene` and `LiveLinkAnimationCore`. A packaged
  game can host a webcam solver or receive from Live Link Face. `LiveLinkSequencer` (Take
  Recorder source) and all `*Editor` modules are not available.
- Creating sources at runtime: the `ULiveLinkSourceFactory` path works in game
  (`LiveLinkSourceFactory.h`:24 says so explicitly); so do `ULiveLinkFaceSourceBlueprint` and
  `UMetaHumanLocalLiveLinkSourceBlueprint`, which only need the client modular feature.
  Presets (`ULiveLinkPreset::AddToClient`) are `BlueprintType` runtime objects.
- Content: the NNE models under `/MetaHumanCoreTech/RealtimeMono/` and the smoothing data
  assets are plugin content — they are cooked only if referenced or if the plugin's content is
  included; reference them (e.g. a `TSoftObjectPtr<UMetaHumanRealtimeSmoothingParams>` in a
  loaded asset) or add the directories to "Additional Asset Directories to Cook".
- NNE runtime: the solver backend must exist in the build — `NNERuntimeORT` provides
  `NNERuntimeORTDml` (Windows, DirectML) and `NNERuntimeORTCpu`; pick the CPU backend via
  `FMonocularAnimationPipelineModels::NNEBackend` for machines without DirectML and monitor
  `ProcessingRate`.
- Media: webcam capture goes through `MediaFrameworkUtilities` / platform media players
  (WMF on Windows); keep the WmfMedia plugin enabled for packaged webcam capture.
- Timecode: `ELiveLinkSourceMode::Timecode` needs a timecode provider in the game; otherwise
  stay on `EngineTime`.
- Editor-only ticking flags on `ULiveLinkComponentController` (`bUpdateInEditor`) are irrelevant
  in game; `bEvaluateLiveLink` (`LiveLinkComponentController.h`:67) is the runtime pause.
- Thread safety: `PushSubject*_AnyThread` / `EvaluateFrame_AnyThread` are any-thread; source
  and subject management (`AddSource`, `RemoveSource`, `SetSubjectEnabled`, settings edits) must
  stay on the game thread (`ILiveLinkClient.h`:54-58).

---

## Source references (UE 5.9)

`Engine/Plugins/Animation/LiveLink/Source/`:
- `LiveLinkSequencer/Private/TakeRecorderSource/TakeRecorderLiveLinkSource.h`:12 — `FLiveLinkSubjectProperty`; :49 `UTakeRecorderLiveLinkSource`; :59 `bReduceKeys`; :63 `SubjectName`; :67 `bSaveSubjectSettings`; :74 `bUseSourceTimecode`; :78 `bDiscardSamplesBeforeStart`.
- `LiveLinkSequencer/Public/MovieSceneLiveLinkTrackRecorder.h`:28 — `UMovieSceneLiveLinkTrackRecorder`; :49 `CreateTrack`; :62 `OnFrameDataReceived`.
- `LiveLinkSequencer/Public/LiveLinkSequencerSettings.h`:22 — `ULiveLinkSequencerSettings`.
- `LiveLinkSequencer/LiveLinkSequencer.Build.cs`:5 — module dependencies.
- `LiveLinkMovieScene/Public/MovieScene/MovieSceneLiveLinkTrack.h`:16 — `UMovieSceneLiveLinkTrack`; :42 `TrackRole`.
- `LiveLinkMovieScene/Public/MovieScene/MovieSceneLiveLinkSection.h`:28 — `UMovieSceneLiveLinkSection`; :85 `SubjectPreset`.
- `LiveLink/Public/LiveLinkPreset.h`:16 — `ULiveLinkPreset`; :49 `ApplyToClientLatent`; :63 `AddToClient`; :67 `BuildFromClient`.
- `LiveLink/Public/LiveLinkSettings.h`:28 — `FLiveLinkRoleProjectSetting`; :72 `ULiveLinkSettings`; :85 `DefaultRoleSettings`; :97 `DefaultLiveLinkPreset`; :115 `DefaultMessageBusSourceMode`; :127 `MessageBusHeartbeatTimeout`; :135 `bReEnableSubjectOnRemoval`.
- `LiveLink/Public/LiveLinkMessageBusSourceFactory.h`:16 — `ULiveLinkMessageBusSourceFactory`.
- `LiveLink/Public/LiveLinkMessageBusSourceSettings.h`:20 — `ULiveLinkMessageBusSourceSettings`.
- `LiveLink/Public/LiveLinkMessageBusFinder.h`:25 — `FProviderPollResult`; :84 `ULiveLinkMessageBusFinder`.
- `LiveLink/Public/LiveLinkMessageBusDiscoveryManager.h`:18 — `FLiveLinkMessageBusDiscoveryManager`.
- `LiveLink/Public/InterpolationProcessor/LiveLinkBasicFrameInterpolateProcessor.h`:16 — `ULiveLinkBasicFrameInterpolationProcessor`; :55 `bInterpolatePropertyValues`.
- `LiveLinkComponents/Public/LiveLinkComponentController.h`:63 — `bDisableEvaluateLiveLinkWhenSpawnable`; :67 `bEvaluateLiveLink`.

`Engine/Source/Runtime/`:
- `LiveLinkInterface/Public/LiveLinkSourceSettings.h`:25 — `ULiveLinkDefaultSourceSettings`; :41 `ELiveLinkSourceMode`; :61 `FLiveLinkSourceBufferManagementSettings`; :162 `ULiveLinkSourceSettings`; :174 `Mode`; :178 `BufferSettings`; :186 `ConnectionString`; :199 `ParentSubject`.
- `LiveLinkInterface/Public/LiveLinkSubjectSettings.h`:84 — `InterpolationProcessor`.
- `LiveLinkInterface/Public/LiveLinkFrameInterpolationProcessor.h`:21 — `FLiveLinkInterpolationInfo`; :62 `ULiveLinkFrameInterpolationProcessor`.
- `LiveLinkInterface/Public/LiveLinkPresetTypes.h`:19 — `FLiveLinkSourcePreset`; :36 `FLiveLinkSubjectPreset`.
- `LiveLinkInterface/Public/ILiveLinkClient.h`:54 — threading contract; :367 `RegisterForSubjectFrames`.
- `LiveLinkInterface/Public/ILiveLinkSource.h`:47 — `RequestSourceShutdown`.
- `LiveLinkMessageBusFramework/Public/LiveLinkProvider.h` — `ILiveLinkProvider`.

`Engine/Plugins/VirtualProduction/Takes/Source/`:
- `TakeRecorder/Public/Recorder/TakeRecorderBlueprintLibrary.h`:26 — `UTakeRecorderBlueprintLibrary`; :49 `StartRecording`; :56 `GetDefaultParameters`; :83 `StopRecording`; :104 `OpenTakeRecorderPanel`.
- `TakeRecorder/Public/Recorder/TakeRecorderPanel.h`:35 — `UTakeRecorderPanel`; :84 `ClearPendingTake`; :132 `GetSources`; :139 `StartRecording`; :152 `CanStartRecording`.
- `TakeRecorder/Public/Recorder/TakeRecorderParameters.h`:19 — `FTakeRecorderUserParameters`; :74 `FTakeRecorderProjectParameters`; :89 `RootTakeSaveDir`; :103 `TakeSaveDir`; :185 `FTakeRecorderParameters`.
- `TakeRecorder/Public/Recorder/TakeRecorder.h`:38 — `ETakeRecorderState`; :72 `UTakeRecorder`; :150 `Initialize`.
- `TakesCore/Public/TakeRecorderSources.h`:55 — `UTakeRecorderSources`; :80 `AddSource`.
- `TakesCore/Public/TakeRecorderSource.h`:32 — `UTakeRecorderSource`.
- `TakesCore/Public/TakeMetaData.h`:215 — `SetSlate`; :223 `SetTakeNumber`.
- `TakeRecorderSources/Public/TakeRecorderActorSource.h`:34 — `ETakeRecorderActorRecordType`; :45 `UTakeRecorderActorSource`; :142 `AddSourceForActor`.
- `TakeTrackRecorders/Public/TrackRecorders/MovieSceneAnimationTrackRecorderSettings.h`:17 — `UMovieSceneAnimationTrackRecorderEditorSettings`.
- `TakeTrackRecorders/Public/TrackRecorders/MovieSceneAnimationTrackRecorder.h`:46 — `UMovieSceneAnimationTrackRecorder`; :73 `GetAnimSequence`.

Other:
- `Engine/Plugins/Messaging/UdpMessaging/Source/UdpMessaging/Public/Shared/UdpMessagingSettings.h`:141 — `UnicastEndpoint`; :151 `MulticastEndpoint`.
- `Engine/Plugins/MetaHuman/MetaHumanLiveLink/Source/MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSourceSettings.h`:34 — `bIsPreset`.
- `Engine/Plugins/MetaHuman/MetaHumanLiveLink/Source/LiveLinkFaceSource/Private/LiveLinkFaceSource.cpp`:100 — preset reconnect.
