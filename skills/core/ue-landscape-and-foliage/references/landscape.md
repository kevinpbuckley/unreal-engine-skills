# Landscape — deep reference

Deep dive for [../SKILL.md](../SKILL.md). Covers component/section dimension math, material
layer setup, edit layers, landscape splines, Nanite landscape, and runtime C++ queries.
Grounded in UE 5.8 (`Engine/Source/Runtime/Landscape/Classes/`) and the official
[Landscape Outdoor Terrain](https://dev.epicgames.com/documentation/unreal-engine/landscape-outdoor-terrain-in-unreal-engine)
and [Landscape Technical Guide](https://dev.epicgames.com/documentation/unreal-engine/landscape-technical-guide-in-unreal-engine)
docs.

## Component / section / quad math

The landscape is a uniform grid of `ULandscapeComponent`s. Each component contains
`NumSubsections × NumSubsections` sections, each `SubsectionSizeQuads` quads on a side.

```
ComponentSizeQuads = NumSubsections × SubsectionSizeQuads
Total landscape quads (one axis) = NumComponentsX × ComponentSizeQuads
Heightmap vertex count (one axis) = Total quads + 1
```

Common recommended setup (32 × 32 components, 4 sections/component, 63 quads/section):
- `ComponentSizeQuads` = 2 × 63 = 126
- Total quads = 32 × 126 = 4032
- Heightmap size = **4033 × 4033 vertices**

Key rule: each section must be a power-of-two number of quads (63 = 64 − 1 for 2×2
subsections; 127 = 128 − 1 for single-section components) so LOD mipmaps fit cleanly.
The engine targets ≤ 1024 components for performance (one render-thread CPU cost per
component, one draw call per section).

Height precision: 16-bit values map to ±256 m at `Z Scale = 100`. Import formats: 16-bit
grayscale PNG, `.r8`, `.r16`, or `.raw` with companion JSON (width/height/bpp).

## Class architecture

```
ALandscape : ALandscapeProxy : APartitionActor
```

`ALandscapeProxy` (abstract, `LandscapeProxy.h`:451) is the runtime class. All streaming
landscape cells are `ALandscapeStreamingProxy` instances pointing back to their parent
`ALandscape` via `LandscapeGuid`. The proxy holds:

- `LandscapeComponents` — `TArray<ULandscapeComponent*>` (index into the component grid).
- `LandscapeMaterial` — the `UMaterialInterface` applied to all components.
- `ComponentSizeQuads`, `SubsectionSizeQuads`, `NumSubsections` — dimension metadata.
- `bEnableNanite`, `NaniteLODIndex`, `bNaniteSkirtEnabled` — Nanite generation settings.
- `bUseDynamicMaterialInstance` — creates per-component `UMaterialInstanceDynamic` at
  runtime; required if you modify landscape material parameters from code.
- `bUsedForNavigation` — opt out for distant/background landscapes to avoid navmesh cost.

`ULandscapeComponent` (`LandscapeComponent.h`:432) extends `UPrimitiveComponent`. It owns
the heightmap texture and weightmap textures for its tile of terrain, drives the LOD
selection per-component, and contributes to the landscape's collision.

## Material layers and `ULandscapeLayerInfoObject`

A landscape material uses one or more `LandscapeLayerBlend` material nodes, each referencing
a named layer. For each such layer:

1. Create a `ULandscapeLayerInfoObject` data asset (`LandscapeLayerInfoObject.h`:60).
   - Assign a `UPhysicalMaterial` (optional) for surface-type queries at runtime.
   - `Hardness` influences paint blending; `bNoWeightBlend` forces binary 0/1 weight.
2. Open the landscape's **Target Layers** panel and assign the created asset to the matching
   layer name.
3. The weightmap (a texture stored per component) records the blended weights at runtime.

Without the `ULandscapeLayerInfoObject` asset, the layer entry appears in the editor UI but
painting is disabled and the material blend node receives zero weight for that layer.

**Landscape grass types:** `ULandscapeGrassType` assets referenced from the landscape
material cause the engine to spawn grass HISM instances procedurally as the camera moves.
Grass uses `UHierarchicalInstancedStaticMeshComponent` under `ALandscapeProxy`
(see `LandscapeProxy.h` — `UHierarchicalInstancedStaticMeshComponent` is forward-declared
at line 30). Runtime grass generation is controlled by `bDisableRuntimeGrassMapGeneration`.

## Edit layers

Edit Layers (`LandscapeEditLayer.h`) are non-destructive sculpt/paint stacks authored in
the editor. Each layer is either a **Height** layer, a **Weight** layer, or a **Blueprint
Brush** layer (`ALandscapeBlueprintBrushBase`). The engine merges them in order at bake
time into the final heightmap and weightmap textures. At runtime, only the baked result
is used — there is no runtime merge cost.

Blueprint brushes provide a C++/Blueprint hook (`AddBrushToLayer`, `RemoveBrush` on
`ALandscape`) for tools that generate heightmap edits procedurally at edit time.

## Landscape splines

`ALandscapeSplineActor` (`LandscapeSplineActor.h`:15) owns a `ULandscapeSplinesComponent`
(forward-declared in `LandscapeProxy.h`:39 as `SplineComponent`). Splines consist of:

- `ULandscapeSplineControlPoint` — a positioned point with tangent handles.
- `ULandscapeSplineSegment` — connects two control points; stores the painted falloff shape.

At cook/build time, the spline deforms terrain beneath it (raise terrain to spline height
within the falloff) and optionally stamps static mesh instances along the segment
(`ControlPointMeshActor.h`, `LandscapeSplineMeshesActor.h`).

World Partition landscapes partition splines into `ALandscapeSplineActor` actors per region;
the `ShouldPartitionSpline()` method on the spline actor controls this.

## Nanite landscape

Enable with `bEnableNanite = true` on the proxy. The engine:
1. Generates a `ULandscapeNaniteComponent` (`LandscapeNaniteComponent.h`) at the LOD
   specified by `NaniteLODIndex` (usually 0 for highest detail).
2. Renders the landscape as a Nanite virtualized mesh on supported hardware.
3. Falls back to standard LOD rendering on non-Nanite hardware.

Caveats:
- Per-LOD material overrides (`PerLODOverrideMaterials`) do not apply to the Nanite mesh.
- A skirt (`bNaniteSkirtEnabled`, `NaniteSkirtDepth`) hides gaps at landscape edges.
- Nanite meshes are regenerated when the heightmap changes; rebuild is an editor operation.
- See [Using Nanite with Landscapes](https://dev.epicgames.com/documentation/unreal-engine/using-nanite-with-landscapes-in-unreal-engine)
  for platform support and known constraints.

## Runtime C++ queries

`ULandscapeInfo` indexes one landscape's components. Get it from
`ALandscapeProxy::GetLandscapeInfo()` (`LandscapeProxy.h`:1244), or for a whole world from
`ULandscapeInfoMap::GetLandscapeInfoMap(World)` (`LandscapeInfoMap.h`:38; a plain `UObject`,
not a subsystem). Neither `ULandscapeInfo` nor `ALandscapeProxy` has a function that returns
a paint layer weight at a location. The height comes from the proxy and works in a game
build; a layer weight comes from the `ULandscapeComponent` under the location, and only in
the editor.

```cpp
if (ALandscapeProxy* Proxy = Cast<ALandscapeProxy>(LandscapeActor))
{
    // Height: editor and game builds, answered by collision. World Z, unset off the landscape.
    const TOptional<float> HeightZ = Proxy->GetHeightAtLocation(WorldLoc);

#if WITH_EDITOR
    // Layer weight: ULandscapeComponent::GetLayerWeightAtLocation is declared inside
    // #if WITH_EDITOR, so this block does not compile in a game build.
    if (const ULandscapeInfo* Info = Proxy->GetLandscapeInfo())
    {
        // Find the component under the location the way GetHeightAtLocation does.
        const FVector Local = Proxy->LandscapeActorToWorld().InverseTransformPosition(WorldLoc);
        const FIntPoint Key(FMath::FloorToInt32(Local.X / Proxy->ComponentSizeQuads),
                            FMath::FloorToInt32(Local.Y / Proxy->ComponentSizeQuads));
        if (ULandscapeComponent* Comp = Info->XYtoComponentMap.FindRef(Key))   // editor-only map
        {
            const float Weight = Comp->GetLayerWeightAtLocation(WorldLoc, LayerInfoObj);   // 0..1
        }
    }
#endif
}
```

- `float ULandscapeComponent::GetLayerWeightAtLocation(const FVector& InLocation,
  ULandscapeLayerInfoObject* LayerInfo, TArray<uint8>* LayerCache = NULL, bool
  bUseEditingWeightmap = false)` (`LandscapeComponent.h`:1263, inside the `WITH_EDITOR` block;
  body in `Private/LandscapeEdit.cpp`:2854). It takes a world location, blends the four
  nearest weightmap samples and returns 0..1. It returns 0 when the component has no data for
  that layer and when the location is not on that component, so a 0 from the wrong component
  looks like an unpainted layer: pick the component first. For many samples on one component,
  pass an empty `TArray<uint8>` as `LayerCache`: the first call fills it with that layer's
  weightmap, so keep one cache per component and layer.
- `ULandscapeInfo::XYtoComponentMap` (`LandscapeInfo.h`:191) is commented "valid in editor
  only"; its key is the component's section base divided by `ComponentSizeQuads`
  (`LandscapeProxy.h`:925). `XYtoCollisionComponentMap` (:193) is valid in a game too, and from
  a collision component (for example a trace hit)
  `ULandscapeHeightfieldCollisionComponent::GetRenderComponent()`
  (`LandscapeHeightfieldCollisionComponent.h`:107) gives the matching `ULandscapeComponent`.
- From Blueprint or editor Python, the component's `EditorGetPaintLayerWeightAtLocation(Location,
  PaintLayer)` (`LandscapeComponent.h`:1023) and `EditorGetPaintLayerWeightByNameAtLocation(
  Location, PaintLayerName)` (:1027) wrap the same call. Both return 0 in a game build
  (`Private/LandscapeBlueprintSupport.cpp`:123, :112).
- **In a game build there is no weightmap query.** Ask for the surface instead:
  `ALandscapeProxy::GetPhysicalMaterialAtLocation(Location)` (`LandscapeProxy.h`:1102), or the
  physical material of a trace hit. Collision stores the physical material of the dominant
  layer at each vertex (`Private/LandscapeCollision.cpp`:1290), so give each layer info its
  own physical material. If gameplay needs real weights, bake them into your own data in the
  editor.

For slope at run time, trace against the landscape's collision (a
`ULandscapeHeightfieldCollisionComponent`) with `GetWorld()->LineTraceSingleByChannel` and
read the hit normal.

## Height queries and what they see

Two ways to read the ground height at a world XY, both answered by the landscape's collision,
not by what is drawn.

**Direct heightfield query.**
`TOptional<float> ALandscapeProxy::GetHeightAtLocation(FVector Location, EHeightfieldSource
HeightFieldSource = EHeightfieldSource::Complex) const` (`LandscapeProxy.h`:1101). It finds the
`ULandscapeHeightfieldCollisionComponent` for that cell through the landscape's `ULandscapeInfo`
and returns the world Z of the heightfield there (`LandscapeCollision.cpp`:2721). Points to know:

- Only X and Y of `Location` are used.
- The result is unset when no collision component is registered for the cell: outside the
  landscape, or a streaming proxy that is not loaded. Test `IsSet()` before `GetValue()`.
- `EHeightfieldSource` (`LandscapeHeightfieldCollisionComponent.h`:33) picks the heightfield:
  `Complex` is the one built at `CollisionMipLevel`; `Simple` exists only when
  `SimpleCollisionMipLevel` is higher than `CollisionMipLevel` (`LandscapeProxy.h`:848-852);
  `Editor` is the editor-only heightfield and is compiled out of builds without editor-only data
  (`LandscapeCollision.cpp`:2557); `None` returns unset.
- It is exported C++ but not a `UFUNCTION`: Blueprint and editor Python cannot call it.
- It cannot return anything but this landscape, which makes it the safe query when bridges,
  rocks or water sit above the terrain.

**Trace.** The landscape answers traces only through its collision components: they use the
`BlockAll` profile (`LandscapeCollision.cpp`:2506), while the render components
(`ULandscapeComponent`) and the Nanite components are `NoCollision` (`Landscape.cpp`:319,
:7345). The proxy's `BodyInstance` (`LandscapeProxy.h`:856, default profile `BlockAll`) is where
a project changes the landscape's object type or responses. A single downward trace returns the
first blocking hit, whatever it is; to be sure the hit is terrain, test
`Hit.GetComponent()->IsA<ULandscapeHeightfieldCollisionComponent>()`. Trace vocabulary:
`ue-physics-and-chaos`.

**What the query does not see.** A `CollisionMipLevel` above 0 makes the collision heightfield
coarser than LOD 0 of the render mesh. World Position Offset in the landscape material is not in
the heightfield unless `bBakeMaterialPositionOffsetIntoCollision` is set, and then only its
vertical part (`LandscapeProxy.h`:868-870). Material displacement on a Nanite landscape is never
in it. Anything placed by a height query therefore needs a margin where the material moves the
surface: see [grounding-cliffs-and-rocks.md](grounding-cliffs-and-rocks.md).

## Key source paths (UE 5.9)

All under `Engine/Source/Runtime/Landscape/Classes/`:
- `Landscape.h` — `ALandscape`:277
- `LandscapeProxy.h` — `ALandscapeProxy`:451; key fields at lines 492, 605, 683, 925–931;
  `CollisionMipLevel`:848, `BodyInstance`:856, `bBakeMaterialPositionOffsetIntoCollision`:870,
  `GetHeightAtLocation`:1101, `GetPhysicalMaterialAtLocation`:1102, `GetLandscapeInfo`:1244
- `LandscapeHeightfieldCollisionComponent.h` — `EHeightfieldSource`:33,
  `ULandscapeHeightfieldCollisionComponent`:42, `GetHeight`:361
- `LandscapeComponent.h` — `ULandscapeComponent`:432, `GetLayerWeightAtLocation`:1263
  (`WITH_EDITOR` only), `EditorGetPaintLayerWeightAtLocation`:1023
- `LandscapeLayerInfoObject.h` — `ULandscapeLayerInfoObject`:60
- `LandscapeSplineActor.h` — `ALandscapeSplineActor`:15
- `LandscapeInfo.h` — `ULandscapeInfo`, `XYtoComponentMap`:191 (editor only),
  `XYtoCollisionComponentMap`:193
- `LandscapeInfoMap.h` — `ULandscapeInfoMap::GetLandscapeInfoMap`:38
- `LandscapeGrassType.h` — `ULandscapeGrassType`
- `LandscapeNaniteComponent.h` — `ULandscapeNaniteComponent`

Under `Engine/Source/Runtime/Landscape/Private/`:
- `LandscapeCollision.cpp` — `ALandscapeProxy::GetHeightAtLocation`:2721,
  `ULandscapeHeightfieldCollisionComponent::GetHeight`:2535, collision profile:2506
- `Landscape.cpp` — render component `NoCollision`:319, proxy `BodyInstance` default:1783,
  Nanite components `NoCollision`:7345
- `LandscapeEdit.cpp` — `ULandscapeComponent::GetLayerWeightAtLocation`:2854
- `LandscapeBlueprintSupport.cpp` — `EditorGetPaintLayerWeightByNameAtLocation`:112,
  `EditorGetPaintLayerWeightAtLocation`:123
