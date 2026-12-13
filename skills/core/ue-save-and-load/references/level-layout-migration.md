# Level renames versus level replacements — checkpoint compatibility

Deep dive for [../SKILL.md](../SKILL.md), continuing
[versioning-and-migration.md](versioning-and-migration.md). Covers what a package redirect does
to saved data, PIE package names in stored keys, layout revisions, telling a failed read from an
incompatible checkpoint, and a worked campaign-save migration with its expected outcomes.

A schema version describes the save *file*. It says nothing about the level a checkpoint was
captured in. When a campaign map is replaced, the quest graph and the objective names can stay
exactly as they were while every world transform and every placed actor changes. Two cases look
the same in the save and need opposite handling:

| | Pure package rename | Replacement with a new layout |
|---|---|---|
| What changed | The package name or folder only | Geometry, placed actors, checkpoint anchors (under a new name or the same one) |
| Stored checkpoint transform | Still correct | Inside terrain, or in mid-air |
| Stored cleared-actor ids | Still name the same actors | Name nothing, or a different actor that reuses the id |
| Handling | Keep the checkpoint, rewrite the key | Compare a layout revision; remap by an explicit table, or restart that mission |

A package redirect makes asset references follow a rename. It cannot tell these cases apart and
it does nothing for the second. Engine facts below are from UE 5.9 source (list at the end of the
page); nothing on this page was run, see [Unverified](#unverified).

## What a package redirect rewrites and what it leaves alone

`[CoreRedirects]` entries are read from every loaded ini file when the object system starts
(`Obj.cpp`:5836, `FCoreRedirects::ReadRedirectsFromIni`, `CoreRedirects.cpp`:2736):

```ini
[CoreRedirects]
+PackageRedirects=(OldName="/Game/Maps/L_Docks", NewName="/Game/Maps/L_Harbor")
; A whole folder uses the "..." marker. 5.9 logs a warning that MatchSubstring= is deprecated.
+PackageRedirects=(OldName="/Game/OldMaps/...", NewName="/Game/Maps/", MatchWildcard=true)
```

A redirect is a lookup the engine consults when it resolves a *path*. It is not a pass over
stored data, and a package redirect changes only the package part of a path: the object name
inside it stays as it was (`FCoreRedirect::RedirectName`, `CoreRedirects.cpp`:1435), so
`/Game/Maps/L_Docks.L_Docks` becomes `/Game/Maps/L_Harbor.L_Docks`. For a `USaveGame` written
with `SaveGameToSlot` (which serializes through `FObjectAndNameAsStringProxyArchive`,
`GameplayStatics.cpp`:2209 and :2312):

| Stored as | Bytes in the save | What a redirect does to it |
|---|---|---|
| `FString` or `FName`: a level name, an actor name, `"L_Docks.PersistentLevel.Guard_3"` | The text; an `FName` is written as a string (`Archive.cpp`:692) | Nothing. The value is read back as written. It is redirected only if game code asks: `FCoreRedirects::GetRedirectedName(ECoreRedirectFlags::Type_Package, FCoreRedirectObjectName(NAME_None, NAME_None, PackageName))` (`CoreRedirects.h`:344, :104) |
| `FSoftObjectPath`, `TSoftObjectPtr<>` | Asset path and sub-path | Nothing to the stored value in a packaged game: `SerializePath` does its fix-ups only in editor builds (`SoftObjectPath.cpp`:375-441). The redirect is tried when the path is resolved or loaded, on a copy (`ResolveObject` :915, `TryLoad` :813, `LoadAsync` :844), and `ToString()` keeps giving the old name. In an editor build the stored path itself can be rewritten on save (`PreSavePath`, :321, called at :381) and on load (:408-431) |
| Hard reference (`TObjectPtr<>` to an asset) | The object's path as a string (`ArchiveUObject.cpp`:173) | The package part is redirected inside `LoadObject` (`UObjectGlobals.cpp`:1274); slot loads create the proxy with `bLoadIfFindFails` true. Object and class redirects only if `bResolveCoreRedirects` is set on the proxy; it defaults to false (`ObjectAndNameAsStringProxyArchive.h`:47) |
| The save class named in the file header | Class path string | Package part only, by the same route (`GameplayStatics.cpp`:2301-2305) |

Package-level consumers follow the redirect: the async loader redirects a requested package name
(`AsyncLoading2.cpp`:701), and `UGameplayStatics::OpenLevelBySoftObjectPtr` travels by the
package name of the path (`GameplayStatics.cpp`:1009). A lookup of the full object path succeeds
only if the asset kept its name.

What follows:

- A level key stored as text is never upgraded by the engine. The game maps old names itself,
  often by passing stored keys through the redirect table as shown in the first row.
- Whichever way an old key reaches the new map (the game's own key normalisation, an explicit
  redirect lookup, or the loader redirecting the package), the checkpoint stored beside it is not
  touched. It still describes the old layout, and it is now applied inside the new one. That is
  the bug this page is about.
- Do not detect an old save by comparing a stored soft path with a literal. The string is the
  old name in a packaged game and can already be the new name in the editor.

## PIE package names in stored keys

- A PIE world lives in a package named `<folder>/UEDPIE_<N>_<Map>`
  (`UWorld::ConvertToPIEPackageName`, `World.cpp`:4424; the prefix comes from
  `UWorld::BuildPIEPackagePrefix`, :4458).
- `UWorld::GetMapName()` returns the short package name with that prefix still on it
  (`World.cpp`:7054). `UGameplayStatics::GetCurrentLevelName(Context, bRemovePrefixString = true)`
  removes the world's `StreamingLevelsPrefix`, which a PIE world sets to the same prefix
  (`GameplayStatics.cpp`:1015, `World.cpp`:4380).
- `static FString UWorld::RemovePIEPrefix(const FString& Source, int32* OutPIEInstanceID =
  nullptr)` removes the first `UEDPIE_<N>_` wherever it stands in the string (`World.h`:4458,
  `World.cpp`:9355). `UWorld::StripPIEPrefixFromPackageName(PackageName, Prefix)` removes a given
  prefix from the asset-name part of a package name (`World.h`:4446).
- `FSoftObjectPath::FixupForPIE` goes the other way: it adds the prefix, in editor builds only
  (`SoftObjectPath.cpp`:950).

Strip the prefix when a key is captured. Saves made by older editor sessions may still hold
prefixed keys, so strip on read as well, on a copy of the key.

## Where the layout version lives

| Carrier | Scope | Use it for |
|---|---|---|
| Engine header (`FSaveGameHeader`, `GameplayStatics.cpp`:114): file tag, format version, package and engine versions, custom versions, class path | Engine | Nothing of yours. The source comment says game versions belong on the save object |
| Custom version: `FCustomVersionRegistration` (`CustomVersion.h`:212). Every registered one is written into the header (`GameplayStatics.cpp`:146) and restored on the reader (:207), so in a `Serialize(FArchive& Ar)` override `Ar.CustomVer(Guid)` returns the number the file was saved with, or -1 (`Archive.h`:271); `Ar.UsingCustomVersion` does nothing while loading (`Archive.cpp`:629) | One number for the whole file, readable only during `Serialize` | Hand-written binary `Serialize` code whose format changes |
| `UPROPERTY() int32 SaveVersion` on the save | The save object's schema | Field renames and splits ([versioning-and-migration.md](versioning-and-migration.md)) |
| **Layout revision**: an integer authored with each level, copied into a checkpoint when it is captured | One level's placed content | Deciding whether a checkpoint's transform and actor ids still mean anything |

The layout revision is data, not schema: level A can change while level B does not, which one
file-wide number cannot express. Bump it whenever placed actors or geometry change enough to
invalidate a stored transform or id. The compatibility test is
`Checkpoint.LayoutRevision == Level.LayoutRevision`, never a comparison of names.

## Read failure is not an incompatible checkpoint

| | Could not read | Read fine, checkpoint not usable |
|---|---|---|
| What happened | The file is missing, damaged, of another class, or from a newer build | The record loaded; one mission's checkpoint was captured in a layout that is gone |
| How it shows | `LoadGameFromSlot` returns null, or the object fails a sanity check | The layout revision differs and no remap applies |
| Response | Leave the file alone: no write, no delete, no slot-index change. Tell the player | Drop that checkpoint only, keep all progress, write the slot once. No error |

- `LoadGameFromSlot` returns null when the slot name is empty, there is no save system or the
  platform read fails (`GameplayStatics.cpp`:2319-2334, :2364); when the buffer is empty (:2287);
  and when the class named in the header cannot be found or loaded (:2301-2316).
- These functions write no log line of their own. What appears comes from lower layers: the
  generic file-based save system reports `Failed to read file` on `LogStreaming`
  (`FileHelper.cpp`:53), and a missing class goes through `LoadObject`, which reports
  `Failed to find object` (`UObjectGlobals.cpp`:1525). Log your own line with the slot name.
- A non-null return is not proof of a complete read. `FMemoryReader` sets its error flag and
  stops copying when asked for more bytes than remain (`MemoryReader.h`:36), and
  `LoadGameFromMemory` does not test the flag. Give the save a field whose default cannot occur
  in a written file (`SaveVersion = 0` below) and treat that default as a failed read. That
  catches a payload that was not read at all; a cut further into the data needs a checksum of
  your own.
- `ISaveGameSystem::DoesSaveGameExistWithResult` returns `ESaveExistsResult` (`OK`,
  `DoesNotExist`, `Corrupt`, `UnspecifiedError`; `SaveGameSystem.h`:26). The generic system only
  ever answers `OK` or `DoesNotExist`, from a file-size test (:124).

## Worked example: a campaign save across a replaced map

Synthetic project. `L_Docks` was rebuilt as `L_Harbor` with a new layout, and a package redirect
points the old name at the new one. `L_Cave` was only renamed to `L_Cavern`. `L_Ridge` never
changed. All three are under `/Game/Maps/`.

```cpp
// CampaignSave.h
USTRUCT()
struct FCheckpointRecord
{
    GENERATED_BODY()
    UPROPERTY() bool bValid = false;
    UPROPERTY() int32 LayoutRevision = 0;       // 0 = captured before the stamp existed
    UPROPERTY() FName AnchorId;                  // authored id of the checkpoint actor
    UPROPERTY() FTransform WorldTransform;       // means something in one layout only
    UPROPERTY() bool bSpawnAtAnchor = false;     // true after a remap: ignore WorldTransform
    UPROPERTY() TArray<FName> ClearedActorIds;   // authored ids, unique within one layout
};

USTRUCT()
struct FLevelRecord
{
    GENERATED_BODY()
    UPROPERTY() FString LevelKey;                // as written; canonical after migration
    UPROPERTY() bool bUnlocked = false;
    UPROPERTY() bool bCompleted = false;
    UPROPERTY() TArray<FName> Rewards;
    UPROPERTY() FCheckpointRecord Checkpoint;
};

UCLASS()
class MYGAME_API UCampaignSave : public USaveGame
{
    GENERATED_BODY()
public:
    UPROPERTY() int32 SaveVersion = 0;           // every written save has >= 1; 0 = not read
    UPROPERTY() TArray<FLevelRecord> Levels;
    UPROPERTY() TArray<FName> Loadout;           // last carried loadout
    UPROPERTY() FString ResumeLevelKey;          // the mission that Continue enters
};
```

The level table is authored data (a data asset in a real project):

```cpp
struct FLayoutRemap
{
    TMap<FName, FName> Anchors;      // old checkpoint anchor -> its counterpart
    TMap<FName, FName> ActorIds;     // old cleared-actor id -> its counterpart
};

struct FLevelLayoutInfo
{
    FString CanonicalKey;                // the key written from now on
    int32 LayoutRevision = 1;            // bump when placed content changes
    TMap<FString, int32> KnownKeys;      // every key ever written -> revision of an unstamped record under it
    TMap<int32, FLayoutRemap> Remaps;    // policy per old revision; no entry = restart the mission
};
```

| `CanonicalKey` | `LayoutRevision` | `KnownKeys` | `Remaps` |
|---|---|---|---|
| `/Game/Maps/L_Harbor` | 2 | `L_Docks` -> 1, `L_Harbor` -> 1 | 1: anchor `Gate` -> `Quay`; ids `Crane_A` -> `Crane_1`, `Guard_02` -> `Guard_Quay_1` |
| `/Game/Maps/L_Cavern` | 1 | `L_Cave` -> 1, `L_Cavern` -> 1 | none needed |
| `/Game/Maps/L_Ridge` | 1 | `L_Ridge` -> 1 | none |

Keys are shown without their `/Game/Maps/` folder; the table holds the full form that was
stored. `L_Harbor` -> 1 is deliberate. The stamp shipped together with the new map, so no build ever
wrote an unstamped Harbor checkpoint; an unstamped record that carries the new name can only be
an old one whose key something else already rewrote (a soft-path key in the editor, an earlier
rename pass). Treat it as the old layout.

```cpp
// CampaignMigration.cpp
#include "Engine/World.h"
#include "Kismet/GameplayStatics.h"

static const int32 GCampaignSaveVersion = 3;

struct FMigrationReport
{
    bool bChanged = false;                   // differs from what was read: write the slot once
    TArray<FString> RestartedMissions;       // canonical keys whose checkpoint was dropped
};

static const FLevelLayoutInfo* FindLevelByAnyKey(TConstArrayView<FLevelLayoutInfo> Table, const FString& Key)
{
    return Table.FindByPredicate([&Key](const FLevelLayoutInfo& Info) { return Info.KnownKeys.Contains(Key); });
}

// Translate a checkpoint into the current layout. All or nothing.
static bool TryRemapCheckpoint(FCheckpointRecord& Cp, int32 FromRevision, const FLevelLayoutInfo& Info)
{
    const FLayoutRemap* Remap = Info.Remaps.Find(FromRevision);
    const FName* NewAnchor = Remap ? Remap->Anchors.Find(Cp.AnchorId) : nullptr;
    if (!NewAnchor)
    {
        return false;                        // no policy for that revision, or no such anchor now
    }
    TArray<FName> NewCleared;
    for (const FName& OldId : Cp.ClearedActorIds)
    {
        const FName* NewId = Remap->ActorIds.Find(OldId);
        if (!NewId)
        {
            return false;                    // one unmapped id would clear the wrong actor, or none
        }
        NewCleared.Add(*NewId);
    }
    Cp.AnchorId = *NewAnchor;
    Cp.ClearedActorIds = MoveTemp(NewCleared);
    Cp.bSpawnAtAnchor = true;                // the old world transform is never reused
    Cp.WorldTransform = FTransform::Identity;
    return true;
}

FMigrationReport MigrateCampaignSave(UCampaignSave& Save, TConstArrayView<FLevelLayoutInfo> Table)
{
    FMigrationReport Report;
    for (FLevelRecord& Rec : Save.Levels)
    {
        // 1. Identity comes from the key as stored, read on a copy. Rec.LevelKey is not rewritten yet.
        const FString StoredKey = UWorld::RemovePIEPrefix(Rec.LevelKey);
        const FLevelLayoutInfo* Info = FindLevelByAnyKey(Table, StoredKey);
        if (!Info)
        {
            continue;                        // a level this table does not own: leave it as read
        }
        const bool bKeyIsOld = !Rec.LevelKey.Equals(Info->CanonicalKey, ESearchCase::CaseSensitive);

        // 2. Which layout was the checkpoint captured in? The stamp if there is one, else the key.
        FCheckpointRecord& Cp = Rec.Checkpoint;
        bool bCheckpointChanged = false;
        if (Cp.bValid)
        {
            const int32 Captured = Cp.LayoutRevision > 0
                ? Cp.LayoutRevision
                : Info->KnownKeys.FindChecked(StoredKey);
            if (Captured != Info->LayoutRevision)
            {
                if (!TryRemapCheckpoint(Cp, Captured, *Info))
                {
                    Cp = FCheckpointRecord();        // restart this mission; progress stays
                    Report.RestartedMissions.Add(Info->CanonicalKey);
                }
                bCheckpointChanged = true;
            }
        }

        // 3. Only now normalise the key, and stamp in the same step: once the old key is gone,
        //    the stamp is the only record of which layout a kept checkpoint belongs to.
        if (bKeyIsOld || bCheckpointChanged)
        {
            if (Cp.bValid)
            {
                Cp.LayoutRevision = Info->LayoutRevision;
            }
            Rec.LevelKey = Info->CanonicalKey;
            Report.bChanged = true;
        }
    }

    // Continue still enters the same mission; without a checkpoint it starts from the beginning.
    const FLevelLayoutInfo* Resume = FindLevelByAnyKey(Table, UWorld::RemovePIEPrefix(Save.ResumeLevelKey));
    if (Resume && !Save.ResumeLevelKey.Equals(Resume->CanonicalKey, ESearchCase::CaseSensitive))
    {
        Save.ResumeLevelKey = Resume->CanonicalKey;
        Report.bChanged = true;
    }
    return Report;
}
```

`bUnlocked`, `bCompleted`, `Rewards` and `Loadout` are never written by the migration: unlocks,
completions, rewards and the carried loadout do not depend on a layout. Objective names from the
quest graph belong with them, outside the checkpoint.

The load path decides between the outcomes and is the only place that writes:

```cpp
enum class ECampaignLoad : uint8 { NoSave, ReadFailed, Loaded, Migrated };

// Rebuilds this slot's entry in the slot index (the summary the menu shows: resume mission,
// has-checkpoint, completed count) from Save, and writes the index only if the entry differs.
void ReconcileSlotIndex(const FString& Slot, int32 User, const UCampaignSave& Save);

ECampaignLoad LoadCampaign(const FString& Slot, int32 User,
    TConstArrayView<FLevelLayoutInfo> Table, UCampaignSave*& OutSave)   // caller keeps OutSave in a UPROPERTY
{
    OutSave = nullptr;
    if (!UGameplayStatics::DoesSaveGameExist(Slot, User))
    {
        return ECampaignLoad::NoSave;
    }

    UCampaignSave* Save = Cast<UCampaignSave>(UGameplayStatics::LoadGameFromSlot(Slot, User));
    if (!Save || Save->SaveVersion < 1 || Save->SaveVersion > GCampaignSaveVersion)
    {
        UE_LOG(LogTemp, Error, TEXT("Save slot '%s' exists but could not be read. File left untouched."), *Slot);
        return ECampaignLoad::ReadFailed;    // no write, no delete, no index change
    }

    const FMigrationReport Report = MigrateCampaignSave(*Save, Table);   // explicit: PostLoad does not run
    OutSave = Save;
    if (Report.bChanged && !UGameplayStatics::SaveGameToSlot(Save, Slot, User))
    {
        return ECampaignLoad::Migrated;      // migrated in memory; the next load repeats it from the old file
    }
    ReconcileSlotIndex(Slot, User, *Save);
    return Report.bChanged ? ECampaignLoad::Migrated : ECampaignLoad::Loaded;
}
```

Rules the sketch follows:

- **Detect before normalising.** A loader that first rewrites `L_Docks` to `L_Harbor` and then
  asks "is this checkpoint for the current level?" finds a matching key and no stamp, and accepts
  a Docks transform inside Harbor. The layout decision uses the key as stored; the key is
  rewritten afterwards, together with the stamp.
- **Idempotent by construction.** Every write is guarded by a detected difference. After one
  pass the key is canonical and the checkpoint is either gone or stamped with the current
  revision, so a second pass takes no branch, `bChanged` stays false and nothing is written.
- **No collateral writes.** Only the slot being loaded is touched, and only when `bChanged`. An
  unknown level's record is skipped. A record that is already canonical and compatible is not
  re-stamped. Do not sweep every slot at start-up: it rewrites files the player did not open,
  and a migration bug then reaches all of them.
- **Slot index follows the slot.** The index is written after the slot, from the migrated
  record, and reconciled on every successful load, so an interrupted run repairs itself next
  time instead of leaving a menu entry that promises a checkpoint the slot no longer has.
- **Stamp at capture.** Gameplay sets `Checkpoint.LayoutRevision` from the level table and
  `SaveVersion = GCampaignSaveVersion` every time it saves. Migration only fills in stamps for
  records it had to rewrite.
- **Check again at use.** When resuming, apply a transform or cleared-actor list only if
  `Cp.bValid && Cp.LayoutRevision == Level.LayoutRevision`. A save that reached the game by
  another route then still cannot place the player inside terrain.

Expected outcomes (keys shortened to the map name):

| Case | Slot as stored | Decision | Result | Slot written |
|---|---|---|---|---|
| Old in-progress | `L_Docks`, no stamp, checkpoint at anchor `Roof` with a world transform and cleared ids; resume `L_Docks` | Harbor; captured 1, current 2; `Roof` has no counterpart | Checkpoint dropped. Unlocks, completions, rewards and loadout untouched. Key and resume become `L_Harbor`; Continue starts that mission from its beginning. Index entry shows no checkpoint. `Migrated` | Once |
| Old in-progress, mappable | As above but anchor `Gate`, cleared `Crane_A`, `Guard_02` | Remap table covers the anchor and every id | Anchor `Quay`, ids translated, spawn at the anchor, stamp 2. `Migrated` | Once |
| Old completed | `L_Docks` completed with rewards, no checkpoint | Harbor; nothing to judge | Key rewritten, completion and rewards kept. `Migrated` | Once |
| Unrelated level | `L_Ridge` only, canonical key | Captured 1, current 1 | Nothing changes. `Loaded` | No |
| Pure rename | `L_Cave`, no stamp, checkpoint with transform and cleared ids | Cavern; captured 1, current 1 | Checkpoint kept unchanged, stamp 1, key `L_Cavern`. `Migrated` | Once |
| New-layout checkpoint | `L_Harbor`, stamp 2 | Captured 2, current 2 | Nothing changes. `Loaded` | No |
| Second load | Any migrated slot above | Keys canonical; stamps current or checkpoint absent | `bChanged` false. `Loaded` | No |
| Unreadable file | Exists; load returns null or `SaveVersion` is 0 | None made | `ReadFailed`. File and index untouched | No |

## Gotchas

- **Actor names are not ids across layouts.** A placed actor's `GetFName()` is unique only inside
  its level. A rebuilt map reuses names such as `Guard_3` for other actors, which is how an old
  save marks unrelated actors as cleared. Use authored ids and tie them to the layout revision.
- **Same package name, new layout.** No redirect and no rename are involved, so only the stamp
  (or, for unstamped records, the `KnownKeys` revision) can reveal it.
- **Two records for one level.** If an earlier build already created a record under the new key
  while the old one still existed, both now share a canonical key. Merge them: OR the progress
  flags, union the rewards, keep the checkpoint that carries the current stamp.
- **Keep remap tables as long as the old saves are supported.** Removing an entry turns a remap
  into a restart for anyone who has not loaded since.
- **Do not guess a position.** "Nearest valid point to the old transform" produces plausible
  wrong places. An anchor table or a restart are the two safe answers.

## Unverified

Read in source or designed on paper; confirm before relying on them.

- **Nothing here was compiled or run.** The C++ is an original sketch against the cited 5.9
  signatures.
- **Editor rewriting of soft paths in a save.** That `PreSavePath` runs for a `USaveGame` written
  or read in an editor build follows from the `WITH_EDITOR` block of `SerializePath`; check by
  saving a soft path to a redirected package in PIE and reading the string back.
- **Level travel by an old package name.** The async loader redirects package names, but
  whether `OpenLevel` with the old name reaches the new map on a package redirect alone was not
  traced: travel first checks that the map package exists (`UEngine::MakeSureMapNameIsValid`,
  `UnrealEngine.cpp`:14957). Try it in the project before relying on it either way.
- **Truncated payload.** That a cut-off save returns a non-null object with defaults follows from
  `FMemoryReader` and `LoadGameFromMemory`; check by loading a deliberately shortened `.sav`.
- **Renamed module or class of the save itself.** `LoadObject<UClass>` applies package redirects
  to the class path in the header, so a `/Script/OldModule` package redirect should keep old
  saves loadable. A renamed class was not traced. Test both with a save written before the
  rename.
- **Log wording.** The two engine messages quoted are the format strings in source, not captured
  output.

## Source (UE 5.9)

- `Engine/Source/Runtime/Engine/Private/GameplayStatics.cpp:114` — `FSaveGameHeader` (custom
  versions written:146, restored:207); `SaveGameToMemory`:2199, `LoadGameFromMemory`:2285,
  `LoadDataFromSlot`:2319, `LoadGameFromSlot`:2364; `OpenLevelBySoftObjectPtr`:1009,
  `GetCurrentLevelName`:1015.
- `Engine/Source/Runtime/CoreUObject/Public/Serialization/ObjectAndNameAsStringProxyArchive.h:22`
  — `FObjectAndNameAsStringProxyArchive`; `bResolveCoreRedirects`:47.
- `Engine/Source/Runtime/CoreUObject/Private/Serialization/ArchiveUObject.cpp:173` — object
  references as path strings; soft paths go to `SerializePath`:279.
- `Engine/Source/Runtime/Core/Private/Serialization/Archive.cpp:692` — `FName` as string;
  `UsingCustomVersion`:629, `CustomVer`:641.
- `Engine/Source/Runtime/Core/Public/Serialization/Archive.h:271` — `CustomVer`;
  `UsingCustomVersion`:2003.
- `Engine/Source/Runtime/Core/Public/Serialization/CustomVersion.h:212` —
  `FCustomVersionRegistration`.
- `Engine/Source/Runtime/Core/Public/Serialization/MemoryReader.h:36` — read past the end sets
  the error flag.
- `Engine/Source/Runtime/Core/Private/Misc/FileHelper.cpp:53` — failed file read warning.
- `Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPath.h:399` — `SerializePath`;
  `PreSavePath`:405, `FixupForPIE`:414, `FixupCoreRedirects`:420.
- `Engine/Source/Runtime/CoreUObject/Private/UObject/SoftObjectPath.cpp:375` — `SerializePath`;
  `PreSavePath`:321, `TryLoad` redirect:813, `LoadAsync`:844, `ResolveObjectInternal`:915,
  `FixupForPIE`:950, `FixupCoreRedirects`:993.
- `Engine/Source/Runtime/CoreUObject/Public/UObject/CoreRedirects.h:335` — `FCoreRedirects`;
  `ECoreRedirectFlags`:41, `FCoreRedirectObjectName` from three names:104,
  `GetRedirectedName`:344.
- `Engine/Source/Runtime/CoreUObject/Private/UObject/CoreRedirects.cpp:2736` —
  `ReadRedirectsFromIni`; `MatchSubstring` deprecation and the `...` marker:2804;
  `FCoreRedirect::RedirectName`:1435.
- `Engine/Source/Runtime/CoreUObject/Private/Serialization/AsyncLoading2.cpp:701` — package
  redirect applied to a requested package name.
- `Engine/Source/Runtime/CoreUObject/Private/UObject/Obj.cpp:5836` — redirects read from every
  ini.
- `Engine/Source/Runtime/CoreUObject/Private/UObject/UObjectGlobals.cpp:1274` — package redirect
  in `ResolveName2`; `Failed to find object`:1525.
- `Engine/Source/Runtime/Engine/Classes/Engine/World.h:4458` — `RemovePIEPrefix`;
  `ConvertToPIEPackageName`:4443, `StripPIEPrefixFromPackageName`:4446,
  `BuildPIEPackagePrefix`:4449, `GetMapName`:3015, `StreamingLevelsPrefix`:1128.
- `Engine/Source/Runtime/Engine/Private/World.cpp:9355` — `RemovePIEPrefix`;
  `ConvertToPIEPackageName`:4424, `GetMapName`:7054.
- `Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp:14957` — `MakeSureMapNameIsValid`.
- `Engine/Source/Runtime/Engine/Public/SaveGameSystem.h:26` — `ESaveExistsResult`; generic
  system:111.
- `Engine/Config/BaseEngine.ini`, section `[CoreRedirects]` — the redirect syntax and wildcard
  forms, in comments.
