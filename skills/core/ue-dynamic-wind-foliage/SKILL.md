---
name: ue-dynamic-wind-foliage
description: Implement UE 5.9 Dynamic Wind for Nanite foliage. Use for migrating painted static foliage or HISM batches to Instanced Skinned Mesh components, rigging plants, importing wind groups, connecting weather, ship wash, push capsules and impact events, or diagnosing motionless plants.
metadata:
  aliases: "dynamic wind, Nanite foliage, vegetation wind, ship wash, push capsule, wind force"
  engine-version: "5.9.0"
  category: world-building
---

# Dynamic Wind for foliage

## Build the rendering path

1. Enable the experimental DynamicWind plugin and the renderer setting `r.Nanite.Foliage=1` before restarting. Use SM6. The Procedural Vegetation Editor enables the plugin as a dependency, but its exported assemblies also need the renderer setting.
2. Enumerate the level's actual populated components. Painted foliage lives under the foliage actor. Designers can also plant the same mesh on independent ISM or HISM actors with different material overrides, culling and transforms. Landscape grass and PCG can generate instances separately. Distinguish rock scatter by mesh identity.
3. Give each species a skeletal mesh with source geometry, skin weights and multiple deforming joints. PVE can export it with wind settings. For an existing static mesh, UE 5.9's `USkeletalMeshConversionSubsystem::ConvertStaticMeshToSkeletalMesh` preserves the source and initially binds every vertex to one bone. Its Python result can contain a Content Browser virtual path starting with `/All/Game`. Remove the `/All` prefix before an object load. Add a rig with `USkeletonModifier`, then assign and commit weights with `USkinWeightModifier`. Anchor the base. Give different parts of a broad crown independent influences. Enable Nanite on the skeletal mesh.
4. Import wind groups from PVE, USD with Dynamic Wind schema, or JSON. `UDynamicWindBlueprintLibrary::ImportDynamicWindSkeletalDataFromJsonString` writes mesh asset user data. The engine plugin includes a schema example in `Resources/PythonExamples/export_dynamic_wind_json.py`. Joint names must match the reference skeleton. Group zero can represent trunk and another group can represent branches. The editor derives mass, drag and inertia from the weighted source geometry. The Wind Mass Viewer displays the baked data.
5. Place a `UInstancedSkinnedMeshComponent` per distinct mesh/material/render-settings batch. Assign the skinned asset and a persistent `UDynamicWindData` transform provider. Use `AddInstances(Transforms, AnimationIndices, bShouldReturnIds, bWorldSpace)`. A zero animation index for each instance is sufficient: the wind provider chooses its shared direction from world rotation. Preserve world transforms, material overrides, culling, shadows, custom data and collision ownership. Disable the previous material wind offset if it bends the same geometry twice. Material parents must support skeletal mesh, instanced skinned mesh and Nanite usage. Save the parents whose permutations changed.
6. In a migration, checkpoint skeletal assets separately from the level. Replace the visible instances only after each destination batch has received its transforms. Keep the planting workflow able to regenerate the new representation after future edits.

## Rig and import an existing plant

For a migration that uses the static-to-skeletal converter, its LOD 0 geometry is cloned from the static mesh's source mesh description. In editor Python, a read-only vertex ID can be populated with `vid = unreal.VertexID(); vid.import_text('(IDValue=17)')`. Read `static_mesh.get_static_mesh_description(0).get_vertex_position(vid)` to assign weights by position. Check that the modifier's vertex count matches the description before assigning weights by index. Save both the skeleton and skeletal mesh after committing weights and importing wind data.

A two-group JSON payload for an already weighted three-joint plant can be built as follows. Substitute its actual bone names.

```python
import json
import unreal

data = {
    "Joints": [
        {"JointName": "root", "SimulationGroupIndex": 0},
        {"JointName": "stem", "SimulationGroupIndex": 0},
        {"JointName": "branch", "SimulationGroupIndex": 1},
    ],
    "SimulationGroups": [
        {"bIsTrunkGroup": True, "Influence": 0.45},
        {"bIsTrunkGroup": False, "Influence": 1.0},
    ],
}
if not unreal.DynamicWindBlueprintLibrary.import_dynamic_wind_skeletal_data_from_json_string(mesh, json.dumps(data)):
    raise RuntimeError(f"Wind import failed for {mesh.get_path_name()}")
```

## Drive weather and local reactions

For a game module that calls the subsystem from C++, add `DynamicWind` to its module dependencies. In the UE 5.9.0 launcher install, `Public/DynamicWindSubsystem.h` includes `DynamicWindLog.h` by name, but Epic ships that file under `Source/DynamicWind/Internal`. If the consumer gets C1083 on that include, add this line in the consuming module's `Build.cs`:

```csharp
PrivateIncludePaths.Add(System.IO.Path.Combine(GetModuleDirectory("DynamicWind"), "Internal"));
```

Feed `FDynamicWindParameters` to the world’s `UDynamicWindSubsystem::UpdateWindParameters`. Direction points downwind in world coordinates. Speed is in m/s. A project using a separate weather system supplies that system's values explicitly.

* **Wash** — Attach a `UDynamicWindForceComponent` to the moving actor. Its sphere radius is in cm and strength is pressure in Pa. Set the cone's forward axis down the exhaust stream. Call setters when changing strength or basis on a registered component.
* **Direct contact** — Attach a Dynamic Wind Push Capsule for bodies pushing branches aside.
* **Impact** — Place a radial force at the confirmed world-space impact, select `EventOnly`, set at least two propagation history samples, register, then call `EmitEvent()`. Keep it alive long enough for propagation across its radius. A component owned by a projectile that gets destroyed on impact can disappear before the wave reaches any plants. Dispatch from the existing cosmetic impact path on rendering clients.
* **Cost** — Mode 1 shares ambient directional tracks and promotes locally affected instances up to a per-mesh budget. Mode 0 gives parametric ambient motion only. The subsystem's debug rings and track counts show promotion and exhaustion. Motion budgets and shadow cost depend on the actual scene.

## Engine source

* `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWind/Public/DynamicWindSubsystem.h`, `DynamicWindParameters.h` and `DynamicWindForceComponent.h` define the runtime inputs.
* `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWindEditor/Private/DynamicWindBlueprintLibrary.h` defines the JSON import entry points.
* `Engine/Source/Runtime/Engine/Classes/Components/InstancedSkinnedMeshComponent.h` defines batch insertion, custom data and transform-provider assignment.
* `Engine/Source/Developer/SkeletalMeshUtilitiesCommon/Private/StaticToSkeletalMeshConverter.cpp` shows the initial binding of every vertex to the chosen bone.

[Epic's UE 5.9 Dynamic Wind guide](https://dev.epicgames.com/documentation/unreal-engine/dynamic-wind-for-nanite-foliage-in-unreal-engine)
