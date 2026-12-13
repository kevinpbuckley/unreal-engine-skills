# Soft object fields in editor Python: read and replace a path without resolving it

Deep dive for [../SKILL.md](../SKILL.md); the general property rules are in
[python-api.md](python-api.md). Covers what the Python getter does to a `TSoftObjectPtr`
(above all a `TSoftObjectPtr<UWorld>` inside a struct in an array), how to read and replace
the stored path as text, which ways of writing the array back reach the disk, what the asset
registry answers, and what to check before a level change.

Every claim is tagged:

- **[source]** follows from the UE 5.9 engine code cited; it holds wherever that code runs.
- **[observed]** seen on UE 5.9.0 in headless runs of a blank C++ project (the `PythonScript`
  commandlet and the full editor with `-ExecutePythonScript`, 2026-12), each result checked
  from a second process where it concerns the disk. It is what the wrapper did, not a contract.

## The rule: the getter resolves, the text does not

Editor Python has no wrapper type for a soft reference. Reading the property hands you the
object, and loads it to do so.

- **[source]** Every object-like property is converted by `PythonizeProperty_Direct` through
  `FObjectPropertyBase::LoadObjectPropertyValue` (`PyConversion.cpp:1397`; `TSoftClassPtr` at
  :1391). For a soft object property that is `FSoftObjectPtr::LoadSynchronous()`
  (`PropertySoftObjectPtr.cpp:255`, `SoftObjectPtr.h:75`): the object if it is in memory,
  otherwise a synchronous load of its package. The same code serves `get_editor_property`,
  attribute access and function return values, on an object or on a struct.
- **[observed]** `row.get_editor_property("map")` and `row.map` returned
  `<Object '/Game/Maps/M_Alpha.M_Alpha' ... Class 'World'>`, and `unreal.find_package` then
  found the map package. Reading the reward field loaded that asset too; so did a top-level
  `TSoftObjectPtr<UWorld>` property of the data asset. An empty field returned `None` and
  loaded nothing.
- **[observed]** Loading the owning asset, reading the array, indexing it, reading the other
  fields and calling `export_text()` on a row loaded none of the soft targets.
- **[source]** `export_text()` on a struct calls `UScriptStruct::ExportText`
  (`PyWrapperStruct.cpp:1505`); a soft property exports through `FSoftObjectPtr::Get()`, which
  only looks in memory, and otherwise prints the stored path (`PropertySoftObjectPtr.cpp:105`).
  `import_text()` parses a path and resolves it only against memory (:139).
- **[source]** A world that arrives this way is an asset load: `UWorld::PostLoad` gives it the
  type `Inactive` (`World.cpp:1691`), and in the full editor `UEditorEngine::OnAssetLoaded`
  initialises it (`EditorEngine.cpp:6487`). **[observed]** with a test helper: `Inactive` and
  initialised in the full editor, `Inactive` and not initialised in the commandlet. It stays
  in memory until a level change or an unload (below).

## The fixture

```cpp
USTRUCT(BlueprintType)
struct FCampaignRow
{
    GENERATED_BODY()
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FName RowId;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FText Title;                    // localized
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TSoftObjectPtr<UWorld> Map;     // the soft map
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TSoftObjectPtr<UObject> Reward; // unrelated
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32 RewardCount = 0;
};
// UCampaignData : UDataAsset  { UPROPERTY(EditAnywhere, BlueprintReadWrite) TArray<FCampaignRow> Rows; }
```

`/Game/Data/DA_Campaign` has two rows, `intro` (map `M_Alpha`) and `finale` (no map yet).
**[observed]** their text, every field present, empty ones included:

```
(RowId="intro",Title=NSLOCTEXT("Campaign", "intro_title", "First Light"),Map="/Game/Maps/M_Alpha.M_Alpha",Reward="/Game/Rewards/M_Reward.M_Reward",RewardCount=3)
(RowId="finale",Title=NSLOCTEXT("Campaign", "finale_title", "Last Light"),Map=None,Reward="/Game/Rewards/M_Reward.M_Reward",RewardCount=5)
```

## Worked example: point `intro` at another map, loading no world

Run as written against the fixture (commandlet); the saved asset was read back in a second
process with the new path, the same title namespace and key, and the same reward.

```python
import re
import unreal

OLD = "/Game/Maps/M_Alpha.M_Alpha"          # complete object path, as export_text() prints it
NEW = "/Game/Maps/M_Gamma.M_Gamma"
MAP_FIELD = re.compile(r'(?:^\(|,)Map=(?:"([^"]*)"|None)(?=[,)])')

def map_path(row):
    """The path stored in row.Map ('' when empty). Text only: nothing is resolved."""
    found = MAP_FIELD.search(row.export_text())
    if found is None:
        raise RuntimeError("no Map field in: " + row.export_text())
    return found.group(1) or ""

def worlds_in_memory():                      # stock; skips the class default object
    return sorted(w.get_path_name() for w in unreal.ObjectIterator(unreal.World)
                  if not w.get_name().startswith("Default__"))

worlds_before = worlds_in_memory()
if not unreal.EditorAssetLibrary.does_asset_exist(NEW):      # registry lookup, no load
    raise RuntimeError(NEW + " does not exist")

# 1. Owners, from the registry (the state on disk).
registry = unreal.AssetRegistryHelpers.get_asset_registry()
soft_only = unreal.AssetRegistryDependencyOptions(
    include_soft_package_references=True, include_hard_package_references=False,
    include_searchable_names=False, include_soft_management_references=False,
    include_hard_management_references=False)
referencers = registry.get_referencers(OLD.split(".")[0], soft_only)
if referencers is None:                      # the registry does not know the package
    raise RuntimeError("unknown package " + OLD)

# 2. Find the row by its text. No referencers: the loop does nothing and step 3 stops.
hits = []
for package_name in referencers:
    owner = unreal.load_asset(str(package_name))             # loads the owner only
    if isinstance(owner, unreal.CampaignData):
        rows = list(owner.get_editor_property("rows"))       # a Python list of copies
        hits += [(owner, rows, i) for i, row in enumerate(rows) if map_path(row) == OLD]
if len(hits) != 1:                           # none, or several: do not guess
    raise RuntimeError("%d rows point at %s" % (len(hits), OLD))

# 3. Edit the copy, put the list back, save the owner.
owner, rows, index = hits[0]
before = rows[index].export_text()
rows[index].import_text('(Map="%s")' % NEW)                  # the other fields keep their values
if rows[index].export_text() != before.replace('Map="%s"' % OLD, 'Map="%s"' % NEW):
    raise RuntimeError("unexpected edit: " + rows[index].export_text())
owner.set_editor_property("rows", rows)                      # a new list: the change is seen
dirty = [p.get_name() for p in unreal.EditorLoadingAndSavingUtils.get_dirty_content_packages()]
if owner.get_outermost().get_name() not in dirty:
    raise RuntimeError("the edit did not dirty the owner: a default save would write nothing")
unreal.EditorAssetLibrary.save_loaded_asset(owner)           # this package only

# 4. Proof: no world came into memory.
assert worlds_in_memory() == worlds_before, worlds_in_memory()
```

Why each guard is there:

- **Compare the whole path, anchored on the field.** `map_path(row) == OLD` cannot match
  `/Game/Maps/M_Alpha2.M_Alpha2`, and the `(?:^\(|,)Map=` anchor cannot match a field named
  `FrontEndMap` or the same path sitting in `Reward`. The empty `finale` row yields `''`.
- **Exactly one hit.** The registry names packages, not fields: two rows, or two assets, can
  point at the same map. With no instruction which one, stop. Run a second time in the same
  process, the script stopped with `0 rows point at ...`.
- **Re-export after `import_text`.** Its return value proves nothing (next table).
- **Check the dirty list before a default save** (see *Writing the array back*).

### What `import_text` accepts **[observed]**

| Text given to a copy of the `intro` row | Returned | Effect |
|---|---|---|
| `(Map="/Game/Maps/M_Gamma.M_Gamma")` | `True` | only `Map` changes; `Title` keeps namespace and key |
| the whole exported text with one token replaced, into `unreal.CampaignRow()` | `True` | re-export equals the edited text |
| `(Map=None)` or `(Map="")` | `True` | field emptied |
| `(Map=)` | `True` | **nothing changes** |
| `(Mapp="/Game/Maps/M_Gamma.M_Gamma")` (no such field) | `True` | nothing changes, nothing logged |
| `(Map="/Game/Maps/M_Nope.M_Nope")` (no such asset) | `True` | stored as written |
| `(Map="/Game/Maps/M_Gamma")` (package name only) | `True` | stored as written, not completed |

The property setter is no alternative for a path: `row.set_editor_property("map", "/Game/...")`
and the same with an `unreal.SoftObjectPath` raise `Cannot nativize 'str' as 'Map'
(SoftObjectProperty)` (it wants a loaded object). `row.set_editor_property("map", None)`
while the target is not in memory raised nothing and **left the field as it was**
**[observed]**: the setter compares the resolved old object, null for an unloaded target,
with the new one and skips the write when they are equal **[source]** (`PyConversion.cpp:1102`,
`EmitPropertyChangeNotifications` :1526). Empty a field with `import_text('(Map=None)')`.

### Writing the array back **[observed]**, each form re-read in a second process

| Form | Package dirty | `save_loaded_asset(owner)` | On disk |
|---|---|---|---|
| `rows = owner.get_editor_property("rows")`; `rows[i] = row`; `owner.set_editor_property("rows", rows)` | no | returns `True`, writes nothing | old value |
| the same, saved with `save_loaded_asset(owner, False)` | no | (forced) | new value |
| `owner.modify()` first, then `rows[i] = row` | yes | written | new value |
| `with rows.edit(i) as e: e.value.import_text(...)` (5.9) | yes | written | new value |
| `rows.append(x)`; `owner.set_editor_property("rows", rows)` | no | returns `True`, writes nothing | old value |
| `new = list(rows)`, edit `new[i]`, `owner.set_editor_property("rows", new)` | yes | written | new value |

**[source]** The array you read is a wrapper around the asset's own array, not a copy
(`PyUtil.cpp:1945`, conversion by reference), so item assignment and `append` change the
loaded asset at once, without a change notification. Setting the same wrapper back is then an
identical value and is skipped (`PyConversion.cpp:1526`). An element you read out is a copy
(`PyWrapperArray.cpp:565`). `save_loaded_asset` passes its only-if-dirty flag to the package
save (`EditorAssetSubsystem.cpp:1385`); **[observed]** for the clean package it returned
`True` and wrote no file.

## What the registry answers **[observed]**

- With soft references only, `get_referencers(package, options)` returned an `unreal.Array`
  of `Name`: the owners for a referenced map, `[]` for a map nothing refers to, and `None`
  for a package the registry does not know. **[source]** The query fails when the package has
  no node (`AssetRegistryState.cpp:2253`), and Python turns a failed bool-with-out-param call
  into `None`. With hard references only the same maps returned `[]`.
- `get_dependencies(owner_package, options)` listed every soft package of the owner (its
  maps and the reward). It is the path-only inventory for a soft property that sits directly
  on an object, where there is no struct to export; it does not say which property.
- Neither call loaded anything.
- **It is the state on disk** (**[source]** the header comment at `IAssetRegistry.h:604`). An
  unsaved edit did not show. Straight after `save_loaded_asset`, in the same script, the old
  referencers were still returned; after
  `registry.scan_modified_asset_files([absolute_uasset_filename])` (`IAssetRegistry.h:858`)
  or in a new process, the new ones. Verify an edit by reading the
  text again, not by asking the registry.

## Before a level change

```python
editor_world = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem).get_editor_world()
strays = [p for p in worlds_in_memory() if p != editor_world.get_path_name()]
dirty_maps = [p.get_name() for p in unreal.EditorLoadingAndSavingUtils.get_dirty_map_packages()]
if strays:                                   # worlds a script loaded as assets
    packages = [unreal.find_package(p.split(".")[0]) for p in strays]
    unloaded, error = unreal.EditorLoadingAndSavingUtils.unload_packages(packages)
    if worlds_in_memory() != [editor_world.get_path_name()]:
        raise RuntimeError("still in memory: %s (%s)" % (worlds_in_memory(), error))
if dirty_maps:                               # someone's unsaved level: not yours to discard
    raise RuntimeError("unsaved maps: %s" % dirty_maps)
unreal.get_editor_subsystem(unreal.LevelEditorSubsystem).load_level("/Game/Maps/M_Beta")
```

Run as written in the full editor after a deliberate `row.get_editor_property("map")`:
`strays` held the map, `unload_packages` returned `(True, Text(""))`, the level loaded.

- **[observed]** What a stray world did to the next `load_level`, with no unload first: in
  seven full-editor runs (plain and World Partition maps; opening the stray map itself or
  another one; the Python wrapper kept or dropped) `load_level` returned `True`, the stray was
  gone afterwards, and no "World Memory Leaks" fatal occurred.
- **[source]** `UEditorEngine::Map_Load` unloads every other map package before it opens one
  (`EditorServer.cpp:2517`) and is fatal only when an already initialised copy of the map
  being opened survives that unload (:2553 to :2579; the general check is
  `CheckForWorldGCLeaks`, :1913). So the fatal needs something that keeps the stray alive.
  None of the runs had such a holder; treat a stray as a risk and remove it, as above.
- **[observed]** A Python variable does not keep it alive. After the level change or the
  unload, the wrapper you held raises `World: Internal Error - ObjectInstance is null!`.
- In a live session expect other worlds in the list that are not strays (preview worlds of
  open asset editors, PIE worlds, sub-levels of the open map); these headless runs had only
  the editor world. Filter before unloading.

### Stock editor API or a project helper?

| Need | Stock in UE 5.9 editor Python | Needs a project or plugin helper |
|---|---|---|
| The open editor world | `UnrealEditorSubsystem.get_editor_world()` | |
| Is a package or object in memory | `unreal.find_package(name)`, `unreal.find_object(None, path)`, `AssetData.is_asset_loaded()`: none of them loads | |
| Every world in memory | `unreal.ObjectIterator(unreal.World)` (includes `/Script/Engine.Default__World`) | a "resident maps" function is a wrapper of the same iteration |
| A world's type, or whether it was initialised | not reflected | a `BlueprintCallable` that reads `UWorld::WorldType` |
| Path of a soft field, unresolved | struct: `export_text()`; owner: registry `get_dependencies` | a `BlueprintCallable` returning `Row.Map.ToSoftObjectPath().ToString()` |
| Set a soft field from a path | struct: `import_text()` | a `BlueprintCallable` that assigns `TSoftObjectPtr<UWorld>(FSoftObjectPath(Path))` after `Modify()` |
| Unload a stray | `EditorLoadingAndSavingUtils.unload_packages([package])` | |
| Refuse a level change on unsaved maps | `load_level(path, policy)` (5.9) | "safe load" helpers add their own checks: read them |

**[observed]** with such helpers in the test project: one returning `FString` gave
`'/Game/Maps/M_Alpha.M_Alpha'`, and `''` for the empty row; one returning `FSoftObjectPath`
gave an `unreal.SoftObjectPath`, whose `repr` and `str()` show no path (use `.export_text()`,
which printed `None` for an empty one); a setter helper that called `Modify()` dirtied the
package and its edit was saved. None of them loaded the map. A name that is not in
`dir(unreal)` of a blank project belongs to some project or plugin: do not assume it exists
in another one.

## Errors and symptoms

| Symptom | Cause and fix |
|---|---|
| A map (or any soft target) is in memory after a "read-only" inventory | A soft property was read through the getter. Read `export_text()` instead; unload with `unload_packages`. |
| `Cannot nativize 'str' as 'Map' (SoftObjectProperty)` / `Cannot nativize 'SoftObjectPath' as 'Object' (allowed Class type: 'World')` | The setter takes a loaded object. Write a path with `import_text('(Map="...")')`. |
| `set_editor_property("map", None)` does nothing | Target not in memory, so old and new both resolve to null. Use `import_text('(Map=None)')`. |
| The edit shows in memory, `save_loaded_asset` returns `True`, the file is unchanged | The array wrapper was edited in place and the package never became dirty. Set a new list, or save with `only_if_is_dirty=False`. |
| `World: Internal Error - ObjectInstance is null!` | A wrapper of a world that a level change or an unload removed. Fetch it again. |
| `get_referencers` returns `None` | The registry has no such package (typo, or not scanned). `[]` means known and unreferenced. |
| Referencers are stale after a save | On-disk data: `scan_modified_asset_files`, or trust the text. |

## Not established

- The "World Memory Leaks" fatal after a getter-loaded map was not reproduced. What keeps a
  stray world alive through the unload (a hard reference from a loaded asset, an open asset
  editor, a Level Instance or sub-level) was not tested.
- All runs were unattended and headless; an interactive editor session and the 5.9
  `execute_python` tool were not run for this.
- `TSoftClassPtr` fields (source says the getter loads the class), soft fields in a `TMap`
  value, structs nested deeper than one array, and Data Table rows were not run.
- A text match can be fooled by a string field whose own value contains `,Map="..."`; not run.

## Source

- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyConversion.cpp` — setter for object properties :1102, getters through `LoadObjectPropertyValue` :1391 and :1397, `EmitPropertyChangeNotifications` :1526
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyUtil.cpp` — `GetPropertyValue` :1935 (by reference :1945)
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyWrapperArray.cpp` — item read is a copy :565
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyWrapperStruct.cpp` — `export_text` :1505, `import_text` :1560
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyWrapperObject.cpp` — `ObjectInstance is null` :180
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyCore.cpp` — `ObjectIterator` :1138, `find_object` :2628, `find_package` :2633
- `Engine/Source/Runtime/CoreUObject/Private/UObject/PropertySoftObjectPtr.cpp` — `ExportText_Internal` :105, `ImportText_Internal` :139, `LoadObjectPropertyValue` :255
- `Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPtr.h` — `FSoftObjectPtr` :37, `LoadSynchronous` :75
- `Engine/Source/Runtime/AssetRegistry/Public/AssetRegistry/IAssetRegistry.h` — `FAssetRegistryDependencyOptions` :147, `K2_GetDependencies` :566, `K2_GetReferencers` :612, `ScanModifiedAssetFiles` :858
- `Engine/Source/Runtime/AssetRegistry/Private/AssetRegistryState.cpp` — `GetReferencers` :2253
- `Engine/Source/Runtime/Engine/Private/World.cpp` — `UWorld::PostLoad` :1691
- `Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp` — `OnAssetLoaded` :6487
- `Engine/Source/Editor/UnrealEd/Private/EditorServer.cpp` — `CheckForWorldGCLeaks` :1913, `Map_Load` :2372, unload of other map packages :2517, fatal :2579
- `Engine/Source/Editor/UnrealEd/Private/Subsystems/EditorAssetSubsystem.cpp` — `SaveLoadedAsset` :1366
- `Engine/Source/Editor/UnrealEd/Public/FileHelpers.h` — `GetDirtyMapPackages` :137, `UnloadPackages` :174
- `Engine/Source/Editor/UnrealEd/Public/Subsystems/UnrealEditorSubsystem.h` — `GetEditorWorld` :50
