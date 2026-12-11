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

## Diagnose and complete a migration

### When a registered plant barely moves

1. Check a reloaded mesh for enabled Dynamic Wind skeletal user data, Nanite, and non-root vertex weights. Check the visible component's transform provider. A force component or a successful mesh import alone proves only that part of the path.
2. Set `DynamicWind.LogBoneDerivation 1` before registering the mesh. Inspect `Saved/DynamicWind/<mesh>.json` for joint mass, drag area, stiffness, and `used_authored_radius`. Loose foliage cards can enclose a fictitious volume when the analyzer estimates wood. One eight-metre card tree produced a 78,356 kg stem and barely responded to 14 m/s wind.
3. For each moving joint in a converted rig, supply a structural profile with the JSON import. Measure the joint span in the reference pose and convert centimetres to metres. Give `AuthoredSegmentLengthM` that length, `AuthoredSampleDistancesM` the increasing distances from zero to the segment end, and `AuthoredRadiusSamplesM` matching positive stem or branch radii. Use the woody or stalk cross-section even when the weighted vertices spread across an entire canopy. Re-import and check the new bake. The same test stem then measured 38 kg. Choose profiles per species and mark grasses as ground cover.
4. Test the rendered result with a fixed camera close to a real instance. Capture only its batch to a scene-depth render target, with temporal AA disabled. Compare two settled calm frames, then apply ambient wind and a local force in separate runs. Count changed silhouette pixels or compare covered-pixel depths in centimetres. Keep the playing camera near the test plant so view-dependent instance promotion runs there. The editor viewport needs real-time redraw for a visual check.

For a short projectile pulse, record the actual detonation position, radius, and elapsed game time at each capture. A fast shot can cross a plant between samples. In one fixed-camera test a 130 Pa pulse registered while every sampled tree-depth pixel matched calm. Record that case as an unverified visual response. Test ship contact separately so its longer-lived force cannot mask the result.

For a fast tracer, log the projectile's actual positions on consecutive game frames. Compare their separation with the authored tail length. Where a moving tail skips part of the path, a short-lived radial segment can span just the uncovered distance using those two observed positions. Sample the terminal position on impact too, and anchor the temporary segment to an object that survives the shot. Tune its persistence separately from the impact pressure. Test a clean fly-through and a detonation beside the crown separately.

### When only bush-sized trees jitter

1. Inspect the source mesh bounds and the scale of a planted instance. A 30 cm woody asset placed at five times its original size looks like a shrub but can receive grass settings from a height-based authoring rule. Identify woody plants by species or authored metadata. Keep the weather settings that already look right on the mature trees.
2. Examine which joints actually carry the crown. If whole branches pivot as one piece, fit a branch base and a second joint toward the outer foliage of that branch. Use the mesh's occupied vertices to place the pivots on asymmetric plants. Anchor vertices at the stem, blend the branch into the tip over a span, and give the corners of small disconnected leaf cards a common blend to preserve their shape. Verify the tip bones carry nonzero weights after reloading.
3. Tune trunk and branch `WindResponseScale` on those assets. For a tremble, try shorter `BaseSettlingTimeScale` and `TipSettlingTimeScale` and a lower group `FlutterFrequencyScale`. Set the matching `bOverride...` toggles for the settling and frequency fields. A new joint changes where the plant can bend, so repeat the motion check after reweighting.
4. Compare one placed instance before and after from the same fixed camera at the same wind speed. Use several frames of a steady breeze, a calm reference, and one mature tree as a control. Measure motion in the crown and lower stem separately. Sample successive frames to distinguish jitter from a sustained lean. Test local contact again at the final settings.

### A canopy or grass patch moves as one piece

Inspect influences on actual vertices. A mature tree can have every vertex weighted and still rotate a whole side of the crown around a single pivot. For trees with distinct lower and upper limbs, fit branch and tip joints to the outer foliage in each height band. Blend across the band boundary, give the upper limbs a leader, and keep the foot anchored. Re-import joint lengths and radii for the new hierarchy and check that the outer vertices carry tip weight.

For grass made of disconnected blade cards, traverse connected vertices in the source mesh description. Keep each blade on one bending chain and blend its weights by height above its own foot. Several nearby blades can share a chain. On tall seed heads, inspect frame-to-frame motion at the normal breeze setting and the base of the clump under local pressure. Trunk settings copied from trees can make the entire tuft swing.

For a multi-level rollout, inventory each shipping map's placements, material overrides and reuse of the same source meshes. A leaf-off alder can use the same skeleton with different materials in two levels. Preserve an existing underwater material that samples a ship or projectile interaction field unless a water-specific comparison justifies replacing it.

For mixed underwater planting, inspect the material actually bound to each component, including individually placed static mesh actors. A material can read the live interaction field without “interactive” in its name. Check its dependencies against the ocean actor's exact render target and parameter collection. When an older plant has only ambient sway, try a copy of its material that adds the existing field to the original world position offset. Set the root and height from that species' mesh bounds. Compare the original and candidate on the same transform in the same frame, with shaders warm. Base color and silhouette should agree in a clear field and after recovery. During a representative local push, look for tip movement with the foot anchored before applying the override to the other placements.

### Camera-streamed Landscape Grass

`FGrassVariety::GrassMesh` takes a static mesh in UE 5.9.0. A painted batch that uses the same plant can already be rigged while the green or dry carpet near the camera still uses static grass. Inspect each Landscape Grass Type and its varieties separately.

In UE 5.9.0, `UGrassInstancedStaticMeshComponent::GetInstanceCount()` can return zero for a visibly populated tile. Landscape supplies a sorted prebuilt render buffer through `AcceptPrebuiltTree`. For a project that mirrors this planting to native Dynamic Wind, use `GetNumRenderInstances()` to detect populated tiles. Hold the instance-data proxy, wait for its pending update on the render thread, and read CPU-backed `FInstanceSceneDataBuffers::GetInstanceToWorld` transforms there. Back on the game thread, recheck the tile's lifetime and count, create its transient instanced skinned counterpart, copy material and cull settings, and hide the source only after successful population. Release the counterpart as the source streams out. Limit concurrent tile work and keep unrelated scatter such as rocks on its original path.

### Weather and gameplay inputs

For excessive motion after a successful rig migration, tune a fixed view live. `DynamicWind.OverrideAmplitude` scales the input to the solver, so 0.1 requests one tenth of the default amplitude. Screen-space displacement also depends on the rig and bend limits. When the crown sway looks right but leaves still vibrate, reduce `DynamicWind.OverrideFlutterFrequencyScaleStart` and `End` for slower flutter, or `DynamicWind.OverrideFlutterAmplitudeScaleStart` and `End` for smaller flutter. Each pair covers the low and high ends of the weather range. Read the values back and inspect motion while both stationary and moving. These overrides are process-wide. Persist them in the project's `[ConsoleVariables]` section when a shared look is intended, or author the corresponding `FDynamicWindParameters` fields per world. Set an override to -1 to return control to those fields.

For a game module that calls the subsystem from C++, add `DynamicWind` to its module dependencies. In the UE 5.9.0 launcher install, `Public/DynamicWindSubsystem.h` includes `DynamicWindLog.h` by name, but Epic ships that file under `Source/DynamicWind/Internal`. If the consumer gets C1083 on that include, add this line in the consuming module's `Build.cs`:

```csharp
PrivateIncludePaths.Add(System.IO.Path.Combine(GetModuleDirectory("DynamicWind"), "Internal"));
```

Feed `FDynamicWindParameters` to the world’s `UDynamicWindSubsystem::UpdateWindParameters`. Direction points downwind in world coordinates. Speed is in m/s. A project using a separate weather system supplies that system's values explicitly.

* **Wash** — Attach a `UDynamicWindForceComponent` to the moving actor. Its sphere radius is in cm and strength is pressure in Pa. Set the cone's forward axis down the exhaust stream. Call setters when changing strength or basis on a registered component.
* **Wind variation texture** — Inspect the `FDynamicWindParameters::WindTexture` supplied by the weather update. UE 5.9.0 copies the whole parameter struct on each update. A newly constructed struct leaves that slot empty, so an earlier assignment can disappear on the next weather tick. The renderer binds `GWhiteTexture` when the slot or its render resource is empty. The texture then contributes a constant sample even while procedural motion and local forces still animate the foliage. If a project authors a variation texture, carry it through every parameter update.
* **Vehicle flybys** — An exhaust cone can miss plants alongside or below the vehicle. For outward displacement there, attach a continuous radial force, aim its forward axis aft, and use `SetHalfHeight` to extend its centerline behind the vehicle. In UE 5.9.0 the shader measures distance from the closest point on that segment. Radius controls the sideways reach. `SetFalloffPower(1.f)` gives linear pressure falloff. Drive pressure from actual movement speed, starting at zero for a vehicle whose parked hull should only affect plants on contact.
* **Flyby test** — In calm weather, capture one plant from a fixed camera while the vehicle passes at a measured speed. Log the actual trajectory and keep the hull capsule clear of the canopy. Compare with the same pass before the change, and capture the plant again after the vehicle leaves. Teleporting a stationary pawn through the plant can pass a contact test while exercising none of the speed-driven wake.
* **Direct contact** — Attach a Dynamic Wind Push Capsule for bodies pushing branches aside.
* **Passing shots** — A cosmetic force attached to the projectile root can disturb nearby plants along the flight path. An aft-facing radial segment gives a fast round some trail length between frames. Use absolute component scale for a radius specified in world centimetres. Use the impact event separately for the burst. In the physical solver, each joint samples pressure at its center of pressure. For a no-collision planting, test an actual round passing through a weighted part of the crown in calm weather and compare its silhouette with a stationary reference. A registered force or a shot fired at the trunk base alone tells little about branch movement.
* **Impact** — Place a radial force at the confirmed world-space impact, select `EventOnly`, set at least two propagation history samples, register, then call `EmitEvent()`. Keep it alive long enough for propagation across its radius. A component owned by a projectile that gets destroyed on impact can disappear before the wave reaches any plants. Dispatch from the existing cosmetic impact path on rendering clients.
* **Sustained beams** — Some enemy turrets or creatures draw a beam between two positions without spawning a projectile. Give each active beam its own continuous radial force. Set the origin to the muzzle, rotate the forward axis toward the visible endpoint, and set `HalfHeight` to the full muzzle-to-end distance in cm. UE 5.9.0 measures the radial field from the closest point on that forward segment. Use the same clipped endpoint as the visual where cover stops the beam. Update the existing force as the beam tracks, and destroy it when the beam ends or is replaced. Test simultaneous mounts and the quiet interval after firing.
* **Falling wrecks** — A lethal hit, a midair fireball and the final ground explosion can be separate callbacks. Emit the foliage pulse once from the resolved terrain contact, using the same world position as the final visual effect. Give it an owner that survives the wreck. Allow at least the travel time (radius in cm divided by propagation speed in cm/s) plus the event tail before cleanup. At UE 5.9.0’s default 3,400 cm/s, a pulse with a 32 m radius takes about 0.94 s just to reach the edge. For a playtest, disable ambient wind, cause a real crash beside a planted tree, and check the event position and fixed-camera foliage motion through impact and recovery.
* **Cost** — Mode 1 shares ambient directional tracks and promotes locally affected instances up to a per-mesh budget. Mode 0 gives parametric ambient motion only. The subsystem's debug rings and track counts show promotion and exhaustion. Motion budgets and shadow cost depend on the actual scene.

## Engine source

* `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWind/Public/DynamicWindSubsystem.h`, `DynamicWindParameters.h` and `DynamicWindForceComponent.h` define the runtime inputs.
* `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWindEditor/Private/DynamicWindBlueprintLibrary.h` defines the JSON import entry points.
* `Engine/Source/Runtime/Engine/Classes/Components/InstancedSkinnedMeshComponent.h` defines batch insertion, custom data and transform-provider assignment.
* `Engine/Source/Developer/SkeletalMeshUtilitiesCommon/Private/StaticToSkeletalMeshConverter.cpp` shows the initial binding of every vertex to the chosen bone.
* `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWindEditor/Public/DynamicWindImportData.h` defines the per-joint structural profile fields. `Engine/Plugins/Experimental/DynamicWind/Source/DynamicWind/Private/DynamicWindMeshAnalyzer.cpp` applies the profile during the mass bake.
* `Engine/Source/Runtime/Foliage/Private/InstancedGrass.cpp` shows how Landscape Grass accepts prebuilt tile data. `Engine/Source/Runtime/Engine/Public/InstanceDataSceneProxy.h` defines the synchronized transform buffer accessors.

[Epic's UE 5.9 Dynamic Wind guide](https://dev.epicgames.com/documentation/unreal-engine/dynamic-wind-for-nanite-foliage-in-unreal-engine)
