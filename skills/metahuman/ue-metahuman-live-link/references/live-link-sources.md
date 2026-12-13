# MetaHuman Live Link sources — deep reference

Deep dive for [../SKILL.md](../SKILL.md). Covers the three sources shipped by the MetaHuman
Live Link plugin — **MetaHuman (Video)**, **MetaHuman (Audio)** and **Live Link Face** — plus
the legacy Apple ARKit source: class hierarchy, how sources and subjects are created, every
settings class an agent can set, calibration and smoothing, the realtime NNE models, and the
network protocol the iPhone app uses. Grounded in UE 5.8
(`Engine/Plugins/MetaHuman/MetaHumanLiveLink/Source/`).

---

## Class hierarchy at a glance

```
ILiveLinkSource                              (LiveLinkInterface)
 ├─ FMetaHumanLocalLiveLinkSource            local solver sources, owns N subjects
 │   ├─ FMetaHumanVideoLiveLinkSource        "MetaHuman (Video)"
 │   └─ FMetaHumanAudioLiveLinkSource        "MetaHuman (Audio)"
 └─ FLiveLinkFaceSource                      "Live Link Face" (iPhone), one subject

ULiveLinkSourceSettings
 ├─ UMetaHumanLocalLiveLinkSourceSettings    RequestSubjectCreation(), bIsPreset
 │   ├─ UMetaHumanVideoLiveLinkSourceSettings   default MonocularAnimationPipelineModels
 │   └─ UMetaHumanAudioLiveLinkSourceSettings
 └─ ULiveLinkFaceSourceSettings              Address / Port / SubjectName, RequestConnect()

ULiveLinkSubjectSettings → ULiveLinkHubSubjectSettings
 └─ UMetaHumanLiveLinkSubjectSettings        calibration, smoothing, head neutrals, PreProcess()
     ├─ UMetaHumanLocalLiveLinkSubjectSettings      state/FPS/timecode, Reload/Remove
     │   ├─ UMetaHumanVideoBaseLiveLinkSubjectSettings   head toggles, monitor image, rotation
     │   │   └─ UMetaHumanVideoLiveLinkSubjectSettings   + MediaSourceCreateParams
     │   └─ UMetaHumanAudioBaseLiveLinkSubjectSettings   mood, intensity, lookahead
     │       └─ UMetaHumanAudioLiveLinkSubjectSettings   + MediaSourceCreateParams
     └─ ULiveLinkFaceSubjectSettings                 head toggles (phone)
```

Factories (`ULiveLinkSourceFactory` subclasses, all `EMenuType::MenuEntry`):
`UMetaHumanVideoLiveLinkSourceFactory`, `UMetaHumanAudioLiveLinkSourceFactory`
(`MetaHumanLocalLiveLinkSource/Private/`), `ULiveLinkFaceSourceFactory`
(`LiveLinkFaceSource/Private/`). Their headers are private, so C++ outside the module reaches
them by class name (`FindFirstObject<UClass>`) or through `ILiveLinkClient::CreateSource` with a
`FLiveLinkSourcePreset` whose `Factory` is set (`LiveLinkPresetTypes.h`:19).

Every subject from any of these sources is pushed with **`ULiveLinkBasicRole`**
(`MetaHumanLocalLiveLinkSubject.cpp`:218, `LiveLinkFaceSource.cpp`:301).

---

## Common: UMetaHumanLiveLinkSubjectSettings

`MetaHumanLiveLinkSource/Public/MetaHumanLiveLinkSubjectSettings.h`:15. Everything here is
`UFUNCTION(BlueprintCallable)` with Set/Get pairs, so it is scriptable from Python.

| Property / function | Line | Meaning |
|---|---|---|
| `bIsLiveProcessing` (Transient) | :39 | True for live subjects; false when the settings object is used for Take Recorder playback, which hides all live-only controls through `EditCondition`. |
| `Properties` + `SetCalibrationProperties` | :46 / :49 | Which curve names calibration touches; default from `FMetaHumanRealtimeCalibration::GetDefaultProperties()` (`MetaHumanLiveLinkSubjectSettings.cpp`:19). |
| `Alpha` + `SetCalibrationAlpha` | :55 / :58 | 0..1 strength of the neutral-frame subtraction. |
| `NeutralFrame` + `SetCalibrationNeutralFrame` | :64 / :67 | The captured neutral values (one float per property). Empty = no calibration. |
| `CaptureNeutralFrameCountdown` | :73 | -1 idle; counts down to 0 then the current frame becomes `NeutralFrame` (`.cpp`:112-116). |
| `Parameters` + `SetSmoothing` | :77 / :80 | `UMetaHumanRealtimeSmoothingParams` data asset. |
| `NeutralHeadTranslation`, `NeutralHeadOrientation`, `NeutralHeadPoseInverse` | :89 / :99 / :108 | Head neutral captured by `CaptureNeutralHeadPose()`; translation output is relative to it. |
| `CaptureNeutrals()` | :114 | Captures both neutral frame and neutral head pose. |
| `CaptureNeutralFrame()` / `CaptureNeutralHeadPose()` | :117 / :120 | Individually. `CaptureNeutralHeadTranslation()` is deprecated since 5.7 (:122). |
| `PreProcess(StaticData, FrameData)` | :129 | Called by the source for every frame: calibration then smoothing (`.cpp`:79-116). |

`EMetaHumanLiveLinkHeadPoseMode` (:142) is a bitmask — `CameraRelativeTranslation`,
`Orientation` — written into every frame's `MetaData.StringMetaData["HeadPoseMode"]`
(`MetaHumanLocalLiveLinkSubject.cpp`:260, `LiveLinkFaceSource.cpp`:425) so downstream
consumers know which head channels are valid.

### Smoothing

`MetaHumanCoreTechLib/Source/MetaHumanCoreTech/Public/MetaHumanRealtimeSmoothing.h`:

- `EMetaHumanRealtimeSmoothingParamMethod` (:19) — `RollingAverage` or `OneEuro`.
- `FMetaHumanRealtimeSmoothingParam` (:26) — `Method`, `RollingAverageFrame` (uint8, default 1,
  :36), `OneEuroSlope` (default 5000, :39), `OneEuroMinCutoff` (default 5, :42).
- `UMetaHumanRealtimeSmoothingParams : UDataAsset` (:46) — `TMap<FName, FMetaHumanRealtimeSmoothingParam> Parameters` (:55), keyed by curve name.
- `FMetaHumanRealtimeSmoothing` (:58) — the worker; `GetDefaultSmoothingParams()` (:65),
  `ProcessFrame(PropertyNames, InOutFrame, DeltaTime)` (:67). Head orientation properties get
  a separate One-Euro path (:80-83).

Shipped assets: `/MetaHumanCoreTech/RealtimeMono/DefaultSmoothing` (loaded by default,
`MetaHumanLiveLinkSubjectSettings.cpp`:22-23) and `/MetaHumanCoreTech/RealtimeMono/HeavySmoothing`.
Create your own `UMetaHumanRealtimeSmoothingParams` asset and assign it with `SetSmoothing()`
to tune per curve (e.g. heavier smoothing on `HeadYaw`, none on `CTRL_expressions_jawOpen`).

Alternative: `UMetaHumanSmoothingPreProcessor` (`MetaHumanSmoothingPreProcessor.h`:13) is a
`ULiveLinkFramePreProcessor` with the same `Parameters` property (:55); add it to any Basic
Role subject's `PreProcessors` array (`LiveLinkSubjectSettings.h`:80) — useful for smoothing a
subject that arrives via Live Link Hub rebroadcast rather than a local source.

### Calibration

`MetaHumanRealtimeCalibration.h`:10 — `FMetaHumanRealtimeCalibration(Properties, NeutralFrame, Alpha)`,
`GetDefaultProperties()` (:16), `ProcessFrame()` (:22). It subtracts the performer's resting
expression from the listed properties, blended by `Alpha`. Calibration is skipped while a
neutral capture countdown is running (`.cpp`:94).

---

## MetaHuman (Video) — local webcam solver

### Source

`FMetaHumanLocalLiveLinkSource` (`MetaHumanLocalLiveLinkSource.h`:16) implements
`ILiveLinkSource`; `GetSourceType()` returns "MetaHuman (Video)" for the video subclass
(`MetaHumanVideoLiveLinkSource.cpp`:13). Key API:

- `CreateSubjectSettings<T>()` (:33) — `NewObject<T>` in the transient package + `Setup()`.
- `RequestSubjectCreation(SubjectName, Settings)` (:42) — creates the `FMetaHumanLocalLiveLinkSubject`, returns its `FLiveLinkSubjectKey`.
- `CreateSubject()` (:56, protected pure virtual) — subclass builds the concrete subject.
- `OnSourceCreated(bIsPreset)` (:54) — distinguishes a fresh source from one restored by a preset (`UMetaHumanLocalLiveLinkSourceSettings::bIsPreset`, `MetaHumanLocalLiveLinkSourceSettings.h`:34).

A source holds many subjects (`TMap<FLiveLinkSubjectKey, TSharedPtr<FMetaHumanLocalLiveLinkSubject>>`, :63) —
one webcam source can drive several performers if you add several subjects, each with its own
device.

### Subject (worker thread)

`FMetaHumanLocalLiveLinkSubject : FRunnable` (`MetaHumanLocalLiveLinkSubject.h`:16) runs a
`UE::MetaHuman::Pipeline::FPipeline` (:54) on its own thread. For video
(`FMetaHumanVideoBaseLiveLinkSubject`, `MetaHumanVideoBaseLiveLinkSubject.h`:19) the pipeline is
`FVideoSourceNode → FUEImageRotateNode → FHyprsenseRealtimeNode (+FNeutralFrameNode)` (:64-67).
Each solved frame becomes `FFrameAnimationData` (:56) → `PushFrameData()`:

```
PropertyValues = [raw controls…, HeadControlSwitch, HeadRoll, HeadPitch, HeadYaw,
                  HeadTranslationX, HeadTranslationY, HeadTranslationZ, MHFDSVersion=1, DisableFaceOverride=1]
MetaData.SceneTime      = sample timecode (ETimeSource System or Media, :33-41)
StringMetaData          = { IsNeutralFrame, HeadPoseMode }
```

(`MetaHumanLocalLiveLinkSubject.cpp`:229-260). Head pose is converted from mesh space to the
head bone with `FMetaHumanHeadTransform::MeshToBone` (:237).

### Settings you can set

`UMetaHumanVideoBaseLiveLinkSubjectSettings` (`MetaHumanVideoBaseLiveLinkSubjectSettings.h`:32):

| Property | Line | Notes |
|---|---|---|
| `bHeadOrientation` / `SetHeadOrientation` | :56 / :59 | Output head rotation curves. Off when head is tracked elsewhere. |
| `bHeadTranslation` / `SetHeadTranslation` | :66 / :69 | Output camera-relative translation (needs a neutral head pose). |
| `bHeadStabilization` / `SetHeadStabilization` | :76 / :79 | Solver-side noise reduction on head pose. |
| `MonocularAnimationPipelineModels` | :86 | Models actually used (copied from source settings at creation). |
| `MonitorImage` / `SetMonitorImage` | :90 / :93 | `EHyprsenseRealtimeNodeDebugImage`: None, Input Video, FaceDetect, Headpose, Trackers, Solver (`HyprsenseRealtimeNode.h`:22). Costs GPU/CPU; leave `None` in production. |
| `Rotation` / `SetRotation` | :104 / :107 | `EMetaHumanVideoRotation` 0/90/180/270 for sideways cameras (:15). |
| `FocalLength` | :114 | Read-only estimate used for translation. |
| `VideoStateEnum` | :52 | `NoFaceDetected`, `SubjectTooFar` when base `StateEnum == DeviceSpecific`. |
| `ConfidenceValue`, `ImageResolution`, `Dropped` | :123 / :130 / :137 | Diagnostics (Transient, BlueprintReadOnly). |

Base `UMetaHumanLocalLiveLinkSubjectSettings` (`MetaHumanLocalLiveLinkSubjectSettings.h`:35)
adds `StateEnum` (`EMetaHumanLocalLiveLinkSubjectState` Unknown/OK/Completed/Error/DeviceSpecific,
:23), `FrameNumber` (:67), `ProcessingRate` / `CaptureRate` (:74/:77), `Timecode` (:80),
`ReloadSubject()` (:86, restarts the pipeline after a device hiccup), `RemoveSubject()` (:89)
and `SetMonitoring(Basic|Advanced, bool)` (:92).

Project-wide defaults for new video subjects: `UMetaHumanVideoLiveLinkSettings`
(`MetaHumanVideoLiveLinkSettings.h`:15, `config=Editor`): `bHeadOrientation`,
`bHeadTranslation`, `MonitorImage`, `MonitorImageHeight`.

### Device discovery and media params

`FMetaHumanMediaSourceCreateParams` (`MetaHumanMediaSourceCreateParams.h`:11) describes the
device: `VideoName`, `VideoURL`, `VideoTrack`, `VideoTrackFormat`, `VideoTrackFormatName`
(and the audio equivalents), plus `StartTimeout` (5 s), `FormatWaitTime` (0.1 s),
`SampleTimeout` (5 s). `EMetaHumanLocalLiveLinkSourceDeviceType`
(`MetaHumanLocalLiveLinkSourceSettings.h`:14): `CaptureDevice`, `MediaBundle`, `MediaSource`,
`MediaProfile` — so a Media Bundle or Media Profile (SDI/NDI capture card) is a valid input,
and a movie file via a Media Source works for offline testing.

`UMetaHumanLocalLiveLinkSourceBlueprint` (`MetaHumanLocalLiveLinkSourceBlueprint.h`:131) wraps
`MediaCaptureSupport::EnumerateVideoCaptureDevices` for scripting:
`GetVideoDevicesOfType` (:139), `GetVideoDevices` (:142), `GetVideoTracks` (:145),
`GetVideoFormats(…, FilterFormats=true)` (:148), `CreateVideoSource` (:151),
`CreateVideoSubject` (:154), and the audio twins (:156-171), plus `GetSubjectSettings` (:175).
Structs: `FMetaHumanLiveLinkVideoDevice` (:16), `FMetaHumanLiveLinkVideoTrack` (:31),
`FMetaHumanLiveLinkVideoFormat` (:46 — `Resolution`, `FrameRate`, `Type`, `Name`).

### NNE models and backend

`FMonocularAnimationPipelineModels` (`HyprsenseRealtimeNode.h`:60): `NNEBackend` (:71),
`FaceDetector` (:75), `FaceHeadPoseTracker` (:79), `FaceSolver` (:83), all
`BlueprintReadWrite`. `SetModelConfiguration(EHyprsenseRealtimeNodeModelConfiguration)` picks
`Default`, `StereoHMC` (head-mounted camera) or `SmallFace` (:52-57).

Defaults (`HyprsenseRealtimeNode.cpp`): backend from a per-platform console variable —
`NNERuntimeORTDml` on Windows, `NNERuntimeCoreML` on Mac, `NNERuntimeORTCpu` elsewhere
(:38-48); models under `/MetaHumanCoreTech/RealtimeMono/` (`HeadPoseTracker`,
`GenericRigSolver`, `StereoHMCRigSolver`; :72-92) or `/MetaHumanCoreML/…` when CoreML. The
plugin depends on **NNERuntimeORT** for this. Set `NNEBackend = "NNERuntimeORTCpu"` on machines
without a DirectML-capable GPU; expect a lower `ProcessingRate`.

---

## MetaHuman (Audio) — local audio-driven solver

Same `FMetaHumanLocalLiveLinkSource` machinery (`GetSourceType()` = "MetaHuman (Audio)",
`MetaHumanAudioLiveLinkSource.cpp`:13); the subject
(`FMetaHumanAudioBaseLiveLinkSubject`, `MetaHumanAudioBaseLiveLinkSubject.h`:17) runs
`FAudioSourceNode → FRealtimeSpeechToAnimNode` (:47-48). Settings
(`UMetaHumanAudioBaseLiveLinkSubjectSettings`, `MetaHumanAudioBaseLiveLinkSubjectSettings.h`:14):

| Property | Line | Notes |
|---|---|---|
| `Level` | :30 | Crude input meter (Transient). |
| `Mood` / `SetMood` | :33 / :36 | `EAudioDrivenAnimationMood`, default `AutoDetect`. |
| `MoodIntensity` / `SetMoodIntensity` | :42 / :45 | 0..1. |
| `Lookahead` / `SetLookahead` | :52 / :55 | 80–240 ms of audio the solver looks ahead; more = better animation, more latency. |

Head pose is not produced from audio; `HeadControlSwitch` stays 0 unless you add head motion
another way. `UMetaHumanAudioLiveLinkSubjectSettings` (`MetaHumanAudioLiveLinkSubjectSettings.h`:13)
adds the `MediaSourceCreateParams` with `AudioName/AudioURL/AudioTrack/AudioTrackFormat`.
Windows uses `AudioMixerWasapi` for capture (`MetaHumanLocalLiveLinkSource.Build.cs`:37-42).
The solver (`FRealtimeSpeechToAnimNode`, `RealtimeSpeechToAnimNode.h`:18) also takes an
`NNEBackend` (:39); its console-variable defaults match the video solver.

---

## Live Link Face — iPhone source

### Protocol

`FLiveLinkFaceSource` (`LiveLinkFaceSource/Private/LiveLinkFaceSource.h`:21;
`GetSourceType()` = "Live Link Face", `.cpp`:26):

1. `InitializeSettings` → `ULiveLinkFaceSourceSettings::Init(this, "ADDRESS:PORT")`
   (`LiveLinkFaceSourceSettings.h`:21); if the address is valid (preset restore) it connects
   immediately (`LiveLinkFaceSource.cpp`:101-113).
2. `Connect()` opens a UDP receive socket, then a `FLiveLinkFaceControl` thread
   (`LiveLinkFaceControl.h`:15) that talks the Capture Protocol Stack **control** channel
   (TCP, `UE::CaptureManager::FControlMessenger`) to the phone at `Host:Port` (default port
   **14785**, `LiveLinkFaceSourceSettings.h`:53), telling it which local UDP port to stream to
   (`LiveLinkFaceSource.cpp`:116-147).
3. The phone answers with its subjects (`FRemoteSubject`: `Id`, `Name`,
   `AnimationType` = `ArKit` | `Mha`, `AnimationVersion`, `PropertyNames`;
   `LiveLinkFaceControl.h`:19-40). `OnSelectRemoteSubject` chooses one; `OnStreamingStarted`
   creates the Live Link subject on the game thread as Basic Role with
   `ULiveLinkFaceSubjectSettings` + `ULiveLinkBasicFrameInterpolationProcessor`
   (`LiveLinkFaceSource.cpp`:287-326). The subject name is the phone's subject name unless
   `SubjectName` was set in the settings (`CustomSubjectName`, `.h`:58).
4. Each UDP packet (`FLiveLinkFacePacket`, `LiveLinkFacePacket.h`:9) carries version, subject
   id, `FQualifiedFrameTime`, `uint16` control values (scaled by `UINT16_MAX`, `.cpp`:31/:443)
   and six head-pose floats (`HeadPoseValueCount = 6`, :12). `ProcessPacket` appends the head
   block and `MHFDSVersion = AnimationVersion` (`.cpp`:378-426) and runs `PreProcess`.

`ULiveLinkFaceSourceBlueprint` (`LiveLinkFaceSourceBlueprint.h`:14) exposes
`CreateLiveLinkFaceSource(OutHandle, OutSucceeded)` (:22 — `MakeShared<FLiveLinkFaceSource>("")`
+ `AddSource`) and `Connect(Handle, SubjectName, Address, OutSucceeded, Port = 14785)` (:25 —
sets address/port/name on the settings and `RequestConnect()`).

### Subject settings (phone)

`ULiveLinkFaceSubjectSettings` (`LiveLinkFaceSubjectSettings.h`:11): `bHeadOrientation` (:18),
`bHeadTranslation` (:27) with Set/Get. Project defaults come from `ULiveLinkFaceSourceDefaults`
(`LiveLinkFaceSourceDefaults.h`:13, `config=Editor`). Both toggles feed `HeadControlSwitch` and
`HeadPoseMode` per frame (`LiveLinkFaceSource.cpp`:388-419).

### Discovery

`FLiveLinkFaceDiscovery` (`LiveLinkFaceDiscovery/Public/LiveLinkFaceDiscovery.h`:21):
construct with `RefreshDelay` (3 s) / `ServerExpiry` (6 s) (:69), bind `OnServersUpdated`
(:84) **before** `Start()` (:75), receive `TSet<FServer>` with `Id`, `Name`, `Address`,
`ControlPort`, `LastSeen` (:27-62). Under the hood it multicasts discovery requests through
`UE::CaptureManager::FDiscoveryMessenger` to `239.255.137.139:27838`
(`CaptureProtocolStack/Private/Discovery/Communication/DiscoveryCommunication.cpp`:10-11) and
listens for responses/notifications. Feed `Address:ControlPort` into `Connect`. The editor's
Live Link Face source panel (`SLiveLinkFaceDiscoveryPanel`) is just a UI over this class.

### App modes

The same app streams either **MetaHuman Animator** data (`Mha` — raw rig controls, head pose
from the device solver) or **ARKit** data (`ArKit` — Apple's 52 blendshapes). The UE source
accepts both into the same Basic Role layout; it is the *consumer* (`ABP_MH_LiveLink`'s
`ARKit_Mapping` remap vs direct curve use) that must match. The `MHFDSVersion` curve carries
the phone's `AnimationVersion` so an AnimBP can branch on it.

---

## Legacy: Apple ARKit source

`Engine/Plugins/Runtime/AR/AppleAR/AppleARKitFaceSupport/`:

- `UAppleARKitLiveLinkSourceFactory` (`Public/AppleARKitLiveLinkSourceFactory.h`:49) —
  `EMenuType::SubPanel`; connection = `FAppleARKitLiveLinkConnectionSettings::Port`
  (`Private/AppleARKitLiveLinkConnectionSettings.h`:15, default **11111**).
- `FAppleARKitLiveLinkSourceFactory` (:32) — static helpers `CreateLiveLinkSource()`,
  `CreateLiveLinkRemotePublisher(RemoteAddr)`, `CreateLiveLinkLocalFileWriter()`.
- `IARKitBlendShapePublisher::PublishBlendShapes(SubjectName, FrameTime, FARBlendShapeMap, DeviceID)` (:16-21).
- Static data = `EARFaceBlendShape` names with the enum prefix stripped
  (`Engine/Source/Runtime/AugmentedReality/Public/ARTrackable.h`:263 — `EyeBlinkLeft` …
  `JawOpen` … `HeadYaw`, `HeadPitch`, `HeadRoll`, `LeftEyeYaw` …), pushed as
  **Basic Role** (`AppleARKitLiveLinkSource.cpp`:29, :192-244).

This is the "Live Link (ARKit)" target of older Live Link Face builds and of
`UAppleARKitFaceMeshComponent`-based iOS apps. It coexists with the MetaHuman Live Link
sources; it does not understand the MHA control protocol.

---

## Source references (UE 5.9)

All paths under `Engine/Plugins/MetaHuman/MetaHumanLiveLink/Source/` unless noted:
- `MetaHumanLiveLinkSource/Public/MetaHumanLiveLinkSubjectSettings.h`:16 — `UMetaHumanLiveLinkSubjectSettings`; :129 `PreProcess`; :142 `EMetaHumanLiveLinkHeadPoseMode`.
- `MetaHumanLiveLinkSource/Private/MetaHumanLiveLinkSubjectSettings.cpp`:18 — default calibration properties; :22 `DefaultSmoothing` path; :79 `PreProcess` body.
- `MetaHumanLiveLinkSource/Public/MetaHumanSmoothingPreProcessor.h`:13 — `UMetaHumanSmoothingPreProcessor`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSource.h`:16 — `FMetaHumanLocalLiveLinkSource`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSourceSettings.h`:14 — `EMetaHumanLocalLiveLinkSourceDeviceType`; :24 `UMetaHumanLocalLiveLinkSourceSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSourceBlueprint.h`:131 — `UMetaHumanLocalLiveLinkSourceBlueprint`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSubject.h`:16 — `FMetaHumanLocalLiveLinkSubject`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanLocalLiveLinkSubjectSettings.h`:35 — `UMetaHumanLocalLiveLinkSubjectSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoBaseLiveLinkSubject.h`:19 — `FMetaHumanVideoBaseLiveLinkSubject`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoBaseLiveLinkSubjectSettings.h`:32 — `UMetaHumanVideoBaseLiveLinkSubjectSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoLiveLinkSubjectSettings.h`:13 — `UMetaHumanVideoLiveLinkSubjectSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoLiveLinkSourceSettings.h`:15 — `UMetaHumanVideoLiveLinkSourceSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoLiveLinkSettings.h`:15 — `UMetaHumanVideoLiveLinkSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanAudioBaseLiveLinkSubject.h`:17 — `FMetaHumanAudioBaseLiveLinkSubject`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanAudioBaseLiveLinkSubjectSettings.h`:14 — `UMetaHumanAudioBaseLiveLinkSubjectSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanAudioLiveLinkSubjectSettings.h`:13 — `UMetaHumanAudioLiveLinkSubjectSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanAudioLiveLinkSourceSettings.h`:15 — `UMetaHumanAudioLiveLinkSourceSettings`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanMediaSourceCreateParams.h`:11 — `FMetaHumanMediaSourceCreateParams`.
- `MetaHumanLocalLiveLinkSource/Private/MetaHumanVideoLiveLinkSourceFactory.h`:13 — `UMetaHumanVideoLiveLinkSourceFactory`.
- `MetaHumanLocalLiveLinkSource/Private/MetaHumanAudioLiveLinkSourceFactory.h`:13 — `UMetaHumanAudioLiveLinkSourceFactory`.
- `MetaHumanLocalLiveLinkSource/Public/MetaHumanVideoLiveLinkSource.h`:9 — `FMetaHumanVideoLiveLinkSource` (moved from `Private/` in 5.8; now exported with `METAHUMANLOCALLIVELINKSOURCE_API`).
- `MetaHumanLocalLiveLinkSource/Private/MetaHumanAudioLiveLinkSource.h`:10 — `FMetaHumanAudioLiveLinkSource`.
- `MetaHumanLocalLiveLinkSource/Private/MetaHumanLocalLiveLinkSubject.cpp`:199 — static layout; :228 frame layout; :236 head pose.
- `MetaHumanLocalLiveLinkSource/Private/MetaHumanLocalLiveLinkSourceBlueprint.cpp`:472 — `CreateVideoSource`; :490 `CreateVideoSubject`.
- `MetaHumanLocalLiveLinkSource/MetaHumanLocalLiveLinkSource.Build.cs`:12 — module dependencies.
- `LiveLinkFaceSource/Private/LiveLinkFaceSource.h`:21 — `FLiveLinkFaceSource`.
- `LiveLinkFaceSource/Private/LiveLinkFaceSource.cpp`:116 — `Connect`; :286 subject creation; :378 `ProcessPacket`; :478 `PushStaticData`.
- `LiveLinkFaceSource/Private/LiveLinkFaceControl.h`:15 — `FLiveLinkFaceControl`; :19 `FRemoteSubject`.
- `LiveLinkFaceSource/Private/LiveLinkFacePacket.h`:9 — `FLiveLinkFacePacket`.
- `LiveLinkFaceSource/Private/LiveLinkFaceSourceFactory.h`:13 — `ULiveLinkFaceSourceFactory`.
- `LiveLinkFaceSource/Private/LiveLinkFaceSubjectSettings.h`:11 — `ULiveLinkFaceSubjectSettings`.
- `LiveLinkFaceSource/Public/LiveLinkFaceSourceBlueprint.h`:14 — `ULiveLinkFaceSourceBlueprint`.
- `LiveLinkFaceSource/Public/LiveLinkFaceSourceSettings.h`:14 — `ULiveLinkFaceSourceSettings`; :52 default port.
- `LiveLinkFaceSource/Public/LiveLinkFaceSourceDefaults.h`:13 — `ULiveLinkFaceSourceDefaults`.
- `LiveLinkFaceDiscovery/Public/LiveLinkFaceDiscovery.h`:21 — `FLiveLinkFaceDiscovery`.

Other (UE 5.8, `Engine/Plugins/`):
- `MetaHuman/MetaHumanCoreTechLib/Source/MetaHumanCoreTech/Public/MetaHumanRealtimeSmoothing.h`:26 — `FMetaHumanRealtimeSmoothingParam`; :46 `UMetaHumanRealtimeSmoothingParams`; :58 `FMetaHumanRealtimeSmoothing`.
- `MetaHuman/MetaHumanCoreTechLib/Source/MetaHumanCoreTech/Public/MetaHumanRealtimeCalibration.h`:10 — `FMetaHumanRealtimeCalibration`.
- `MetaHuman/MetaHumanCoreTechLib/Source/MetaHumanPipelineCore/Public/Nodes/HyprsenseRealtimeNode.h`:22 — `EHyprsenseRealtimeNodeDebugImage`; :52 `EHyprsenseRealtimeNodeModelConfiguration`; :60 `FMonocularAnimationPipelineModels`.
- `MetaHuman/MetaHumanCoreTechLib/Source/MetaHumanPipelineCore/Private/Nodes/HyprsenseRealtimeNode.cpp`:38 — backend console variables; :71 model paths.
- `MetaHuman/MetaHumanCoreTechLib/Source/MetaHumanPipelineCore/Public/Nodes/RealtimeSpeechToAnimNode.h`:18 — `FRealtimeSpeechToAnimNode`.
- `VirtualProduction/CaptureManager/CaptureManagerCore/Source/CaptureProtocolStack/Public/Discovery/DiscoveryMessenger.h`:20 — `FDiscoveryMessenger`.
- `VirtualProduction/CaptureManager/CaptureManagerCore/Source/CaptureProtocolStack/Private/Discovery/Communication/DiscoveryCommunication.cpp`:10 — multicast port/address.
- `Runtime/AR/AppleAR/AppleARKitFaceSupport/Source/AppleARKitFaceSupport/Public/AppleARKitLiveLinkSourceFactory.h`:16 — `IARKitBlendShapePublisher`; :49 `UAppleARKitLiveLinkSourceFactory`.
- `Runtime/AR/AppleAR/AppleARKitFaceSupport/Source/AppleARKitFaceSupport/Private/AppleARKitLiveLinkConnectionSettings.h`:15 — port 11111.
- `Runtime/AR/AppleAR/AppleARKitFaceSupport/Source/AppleARKitFaceSupport/Private/AppleARKitLiveLinkSource.cpp`:192 — `PublishBlendShapes`.
- `Animation/LiveLink/Source/LiveLink/Public/InterpolationProcessor/LiveLinkBasicFrameInterpolateProcessor.h`:16 — `ULiveLinkBasicFrameInterpolationProcessor`.

Engine core (`Engine/Source/Runtime/`):
- `LiveLinkInterface/Public/ILiveLinkSource.h`:16 — `ILiveLinkSource`.
- `LiveLinkInterface/Public/LiveLinkSourceFactory.h`:28 — `ULiveLinkSourceFactory`.
- `LiveLinkInterface/Public/LiveLinkFramePreProcessor.h`:42 — `ULiveLinkFramePreProcessor`.
- `LiveLinkInterface/Public/LiveLinkPresetTypes.h`:19 — `FLiveLinkSourcePreset`.
- `LiveLinkInterface/Public/Roles/LiveLinkBasicRole.h`:21 — `ULiveLinkBasicRole`.
- `AugmentedReality/Public/ARTrackable.h`:263 — `EARFaceBlendShape`.
