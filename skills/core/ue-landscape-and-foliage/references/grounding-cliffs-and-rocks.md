# Grounding cliff and rock meshes on steep slopes

Deep dive for [../SKILL.md](../SKILL.md). A placement recipe for cliff scans and rock outcrops
that a camera can fly over and behind: inspect the asset, test the whole footprint against the
landscape instead of one point, decide how far to sink it, and reject what cannot be grounded.
Engine facts are from UE 5.9 source (list at the end). Nothing here was run in an editor: the
[Unverified](#unverified) list says what to confirm.

## Why a placement that looks right from the valley fails from the air

- **One-sided scans.** A cliff facade is often a scanned front with a flat cut back, an open top
  edge and no underside. From below the terrain hides all three. From above or behind the camera
  sees the cut, or sky through the shell.
- **Pivot-only placement.** The Foliage tool and most scatter scripts place the pivot on one trace
  hit and test the slope of one normal (see
  [foliage-and-hism.md](foliage-and-hism.md#placement-rules-the-foliage-tool-applies)). A long
  footprint rotated across a slope break keeps its uphill end on the ledge and leaves the downhill
  end in the air.
- **Nanite does not add geometry.** `FMeshNaniteSettings::bEnabled` (`EngineTypes.h:3293`) changes
  how the mesh's own triangles are stored and drawn. A missing back or underside stays missing.

## Step 1 — inspect the asset before scattering it

Look at each mesh once, alone, from all six sides, and record:

| Check | What to record | Consequence |
|---|---|---|
| Back and top | Closed, or cut flat / open | Open: it is a *facade*. Use it only where terrain covers the cut from every reachable camera position |
| Underside | Closed, or open ring | Open: every part of the base ring must end below ground |
| Pivot | `UStaticMesh::GetBoundingBox()` gives the local box (`StaticMesh.h:2247`); the pivot is the local origin, so `Min.Z` is how far the base sits below (negative) or above (positive) it | Feeds the footprint check |
| Base band | Height of the lowest part that may disappear underground without changing the read of the rock | `MaxEmbed` for this asset |
| Silhouette | Does it read as one mass from above, or as a thin shell | Thin shells are facades whatever their underside |

`GetBoundingBox()` includes the asset's bounds extensions, so a mesh with a positive or negative
bounds extension reports a larger box than its triangles (`StaticMesh.cpp:5584`). Measure the
support footprint (the outline of the base band) when it is clearly smaller than the box: a mesh
that overhangs its own base does not need ground under the overhang.

Sort the library into two groups and treat them differently:

- **Closed outcrops** (closed all round, thick): safe for an aerial camera once the footprint check
  passes.
- **One-sided facades**: not safe on their own. See
  [Continuous cliff or separate rocks](#continuous-cliff-on-the-landscape-or-closed-rocks-on-ledges).

## Step 2 — the footprint check

For a candidate instance transform (location, yaw, scale; keep large rocks upright):

1. **Transform the footprint.** Take the base rectangle in mesh space (`Min.X..Max.X`,
   `Min.Y..Max.Y` at `Z = Min.Z`) and transform each sample point with the instance transform.
   `FTransform` applies scale, then rotation, then translation (`TransformVectorized.h:52`), so
   a non-uniform scale stretches the footprint along the mesh's own axes before the yaw turns it.
2. **Sample the perimeter and the centre.** Four corners, four edge midpoints and the centre are
   the minimum. On a footprint longer than a few landscape quads add points along the long edges,
   no further apart than one quad (the landscape actor's X/Y scale in cm).
3. **Read the ground height under each sample** from the landscape only (next section).
4. **Compute the gap** at each sample: `gap = base Z of the sample - ground Z`. Positive is
   daylight under the base, negative is base already underground.
5. **Derive three numbers:**
   - `Hang = max(gap)`: the worst overhang, on the downhill edge.
   - `Embed = max(0, Hang + Margin)`: how far to lower the pivot so that edge ends below ground.
   - `Burial = Embed - min(gap)`: how deep the base then sits under the highest ground it covers.
6. **Decide.** Accept when every sample found landscape, `Embed <= MaxEmbed` and
   `Burial <= MaxBurial`. Otherwise reject, or retry with another yaw or a position further from
   the break. `Embed > MaxEmbed` means insufficient support: the asset would have to sink further
   than its base band allows. `Burial > MaxBurial` means the uphill side would be swallowed.

`Margin` covers what the height query cannot see (next section). `MaxEmbed` and `MaxBurial` are
per asset, from step 1; a fraction of the scaled mesh height is a workable start (25 % and 40 %
in the example below).

## What the ground query must and must not include

**Include only terrain.** The surface that should carry a rock is the landscape, plus any static
mesh you have deliberately made part of the ground. A downward trace that returns the first
blocking hit will happily return a bridge deck, a previously placed rock, a water surface or a
blocking volume, and the footprint then "passes" on top of something that is not terrain.

Two ways to ask for landscape and nothing else:

- **Query the heightfield directly.** `ALandscapeProxy::GetHeightAtLocation(FVector Location,
  EHeightfieldSource HeightFieldSource = EHeightfieldSource::Complex)` returns
  `TOptional<float>` world Z (`LandscapeProxy.h:1101`). It cannot hit anything but that
  landscape. Details and limits are in
  [landscape.md](landscape.md#height-queries-and-what-they-see).
- **Trace and filter by component class.** Use a *multi* trace by object type so that hits
  behind the first are returned (ByObjectType versus ByChannel is explained in
  `ue-physics-and-chaos`, `references/traces-and-queries.md`), then keep the hit whose component
  is a `ULandscapeHeightfieldCollisionComponent`. The object type cannot do the filtering: the
  landscape's collision component uses the `BlockAll` profile (`LandscapeCollision.cpp:2506`) and
  a static mesh actor's component does too (`StaticMeshActor.cpp:34`), so both are
  `ECC_WorldStatic`. The Foliage tool's own landscape filter is the same class test
  (`FoliageEdMode.cpp:270`).

```cpp
// All WorldStatic hits on a vertical ray; returns the landscape's, wherever it is in the list.
TOptional<double> TraceLandscapeZ(const UWorld& World, const FVector& At, double TopZ, double BottomZ)
{
    const FCollisionQueryParams Params(SCENE_QUERY_STAT(GroundingTrace), /*bTraceComplex=*/true);
    TArray<FHitResult> Hits;
    World.LineTraceMultiByObjectType(Hits, FVector(At.X, At.Y, TopZ), FVector(At.X, At.Y, BottomZ),
        FCollisionObjectQueryParams(ECC_WorldStatic), Params);
    for (const FHitResult& Hit : Hits)
    {
        const UPrimitiveComponent* Component = Hit.GetComponent();
        if (Component && Component->IsA<ULandscapeHeightfieldCollisionComponent>())
        {
            return Hit.ImpactPoint.Z;
        }
    }
    return {};   // a bridge, a rock or nothing at all: not support
}
```

A static mesh that is meant to be ground needs an explicit mark (an actor tag, a dedicated object
channel) that the filter tests. "Anything static" is not a definition of ground.

**Rendered surface versus queried surface.** Both queries read collision, not pixels:

| What moves the rendered surface | Seen by the height query or a trace? |
|---|---|
| Landscape sculpting, edit layers, splines (baked into the heightmap) | Yes, at the collision resolution: `CollisionMipLevel` above 0 makes the collision heightfield coarser than the rendered one (`LandscapeProxy.h:848`) |
| Landscape material World Position Offset | No, unless `bBakeMaterialPositionOffsetIntoCollision` is set on the proxy, and then only the vertical part (`LandscapeProxy.h:870`) |
| Nanite landscape rendering | The Nanite landscape components are created with no collision (`Landscape.cpp:7345`); queries still read the heightfield collision component |
| Material displacement on a Nanite surface (`UMaterial::bEnableTessellation`, `DisplacementScaling`; `Material.h:589`, `:505`) | No. It is a material output evaluated when drawing |
| World Position Offset or displacement on the rock's own material | No. A static mesh's complex collision is the vertex data of its `LODForCollision` LOD, or of `ComplexCollisionMesh` when one is assigned (`StaticMesh.cpp:9925`, `:9953`) |

So add to `Margin` the largest distance the *rendered* ground can sit below the queried ground:
the collision mip error on rough terrain plus any downward displacement of the landscape
material. With `FDisplacementScaling` the offset runs from `-Center * Magnitude` to
`(1 - Center) * Magnitude` (`NaniteResources.cpp:811`); the defaults 4.0 and 0.5 give -2 to +2
(`EngineTypes.h:3474`).

## Worked example: passes the centre trace, fails the footprint

Units are cm, Z up. Checkable by hand.

- **Terrain.** A ledge at Z = 1000 for X <= 100. Beyond the break at X = 100 the ground falls at
  45 degrees: `ground(X) = 1000 - (X - 100)`.
- **Mesh.** Local box `Min (-400, -80, -40)`, `Max (400, 80, 360)`: an oblong outcrop 8 m by
  1.6 m, base 40 below the pivot, 400 tall.
- **Instance.** Pivot at (0, 0, 1000), the centre trace hit. Uniform scale 1.25, yaw 36.87
  degrees (cos 0.8, sin 0.6), upright. Scaled half extents 500 by 100, base Z = 1000 - 50 = 950,
  scaled height 500. Local +X maps to world (0.8, 0.6), local +Y to (-0.6, 0.8).
- **Thresholds.** `Margin` 10, `MaxEmbed` 125 (25 % of 500), `MaxBurial` 200 (40 % of 500).

| Sample | Scaled local XY | World XY | Ground Z | Gap (950 - ground) |
|---|---|---|---|---|
| Centre | (0, 0) | (0, 0) | 1000 | -50 |
| +X midpoint | (500, 0) | (400, 300) | 700 | 250 |
| -X midpoint | (-500, 0) | (-400, -300) | 1000 | -50 |
| +Y midpoint | (0, 100) | (-60, 80) | 1000 | -50 |
| -Y midpoint | (0, -100) | (60, -80) | 1000 | -50 |
| Corner (+X, +Y) | (500, 100) | (340, 380) | 760 | 190 |
| Corner (+X, -Y) | (500, -100) | (460, 220) | 640 | **310** |
| Corner (-X, +Y) | (-500, 100) | (-460, -220) | 1000 | -50 |
| Corner (-X, -Y) | (-500, -100) | (-340, -380) | 1000 | -50 |

- **Centre-only test: pass.** The pivot is on the ledge, the normal there is vertical (0 degrees,
  inside the default `GroundSlopeAngle` of 0 to 45) and the base is 50 under the surface.
- **Footprint test: reject.** `Hang` = 310. `Embed` = 310 + 10 = 320, which is more than
  `MaxEmbed` 125. `Burial` = 320 - (-50) = 370, which is more than `MaxBurial` 200. Sunk only to
  the allowed 125, the corner would still hang 310 - 125 = 185 above the slope.
- **Same asset, accepted.** Yaw 90 degrees at the same pivot puts the long axis along the break:
  the samples span X = -100..100, every gap is -50, `Embed` = 0, `Burial` = 50. Or keep the yaw
  and move the pivot to X = -300: the worst corner is then at X = 160, ground 940, gap 10, so
  `Hang` = 10, `Embed` = 20 (pivot Z 980) and `Burial` = 20 + 50 = 70.

## C++ sketch of the check

Original illustration against the signatures cited below, not compiled for this guide. Needs the
`Landscape` module. `GetHeightAtLocation` is not a `UFUNCTION`, so Blueprint and editor Python
cannot call it; a Python version has to trace instead (see [Unverified](#unverified)).

```cpp
#include "Engine/StaticMesh.h"
#include "LandscapeProxy.h"

struct FGroundingResult
{
    bool   bAccept = false;
    double Hang    = 0.0;   // worst base-above-ground with the transform as given
    double Embed   = 0.0;   // lower the pivot by this much
    double Burial  = 0.0;   // deepest base-below-ground after lowering
};

FGroundingResult CheckFootprint(const ALandscapeProxy& Landscape, const UStaticMesh& Mesh,
    const FTransform& Instance, double Margin, double MaxEmbed, double MaxBurial)
{
    const FBox Box = Mesh.GetBoundingBox();          // mesh space; the pivot is the origin
    FGroundingResult Result;
    double MinGap = TNumericLimits<double>::Max();
    double MaxGap = TNumericLimits<double>::Lowest();

    for (int32 Ix = 0; Ix <= 2; ++Ix)
    {
        for (int32 Iy = 0; Iy <= 2; ++Iy)            // 3 x 3: corners, edge midpoints, centre
        {
            const FVector Local(FMath::Lerp(Box.Min.X, Box.Max.X, Ix * 0.5),
                                FMath::Lerp(Box.Min.Y, Box.Max.Y, Iy * 0.5), Box.Min.Z);
            const FVector World = Instance.TransformPosition(Local);
            const TOptional<float> Ground =
                Landscape.GetHeightAtLocation(World, EHeightfieldSource::Complex);
            if (!Ground.IsSet())
            {
                return Result;                       // off the landscape or not loaded: reject
            }
            const double Gap = World.Z - Ground.GetValue();
            MinGap = FMath::Min(MinGap, Gap);
            MaxGap = FMath::Max(MaxGap, Gap);
        }
    }

    Result.Hang    = MaxGap;
    Result.Embed   = FMath::Max(0.0, MaxGap + Margin);
    Result.Burial  = Result.Embed - MinGap;
    Result.bAccept = Result.Embed <= MaxEmbed && Result.Burial <= MaxBurial;
    return Result;
}
```

Fed the example above it returns `Hang` 310, `Embed` 320, `Burial` 370, `bAccept` false. Apply
an accepted result by lowering the instance location by `Embed` along world Z before
`AddInstance` / `AddInstances`.

## Foliage type settings that matter for rocks

Property names are from `UFoliageType` (`FoliageType.h`); what the tool does with them is in
[foliage-and-hism.md](foliage-and-hism.md#placement-rules-the-foliage-tool-applies).

- `AlignToNormal` (default on): tilts the instance to the normal at the pivot. Turn it off for
  large rocks and cliff pieces. The tilt comes from one point, so across a slope break it leans
  the whole footprint by the wrong angle, and tilted strata give a scan away.
- `ZOffset` (interval, default 0..0): negative values sink the instance. It is one random range
  for the whole type, not a per-instance answer; use it for a constant base-band sink and let the
  footprint check supply the rest.
- `GroundSlopeAngle` (default 0..45): a filter on the normal at the pivot only. It keeps rocks
  off steep faces. It does not see a break under the far end.
- `CollisionWithWorld` (default off): adds a ledge test at four points and a box overlap test.
  Its tolerance is as large as the footprint radius, so it does not replace the check above.
- `Scaling`, `ScaleX` / `ScaleY` / `ScaleZ`, `RandomYaw`: every scale and yaw the type allows is
  a different footprint. Run the check with the transform the instance will really have.

## Editor review

Numbers pass placements; eyes pass looks. For every batch look at a sample of instances from:

- **The reverse side.** Put the camera uphill of or behind the rock, above it, looking down the
  slope. This is where a cut back, an open top or a thin shell shows.
- **A grazing angle.** Put the camera just above the terrain on the downhill side and look along
  the contact line, with the sky or a bright surface behind. A gap shows as a line of light.
  Then do the same from underneath the downhill edge looking up.
- **Collision view.** The Player Collision and Visibility Collision view modes
  (`VMI_CollisionPawn`, `VMI_CollisionVisibility`; `EngineBaseTypes.h:1033`) draw what queries
  see. Compare with the lit view where the landscape material displaces or the collision mip is
  coarse.
- **The far LOD.** Fly out until the landscape drops LODs and check the contact line again; the
  rendered terrain moves while the rock does not.

## Continuous cliff on the landscape, or closed rocks on ledges

A heightfield has one height per XY position. It cannot overhang and it is closed from every
camera angle: there is no back and no underside, and collision matches by construction. Its
weakness is texture stretch on near-vertical faces, which is a material problem (triplanar
projection on steep slopes: `ue-auto-landscape-materials`).

- **Keep the continuous wall on the landscape** when the camera can reach above or behind it,
  when it runs for hundreds of metres, or when gameplay collides with it. Sculpt the face, shade
  it by slope, and accept a slightly softer profile.
- **Use closed outcrops as accents** on ledges, benches, talus fans and the cliff foot, where the
  footprint check passes with a small `Embed`. They break the heightfield's smooth profile where
  the eye looks.
- **Use one-sided facades only where terrain backs them**: the top edge and both ends buried in
  landscape, and no camera path behind. A canyon seen only from the floor qualifies. An island
  cliff under a flying camera does not.
- **Do not stack facades to fake a wall under an aerial camera.** Each one adds a back, a top
  edge and a base that all have to be hidden.

## Unverified

Read in source or derived by hand; confirm before relying on them.

- **Nothing in this file was run.** The C++ sketches were written against the cited 5.9
  signatures and not compiled.
- **`GetHeightAtLocation` in landscape holes and on unloaded proxies.** It returns an unset
  optional when no collision component is registered for the cell. Whether it still returns a
  height inside a painted hole was not tested: sample a known hole and look.
- **`CollisionWithWorld` on the worked example.** By the arithmetic of
  `AInstancedFoliageActor::CheckCollisionWithWorld` the example placement would pass the built-in
  ledge test. Confirm by painting that asset on such a break with the option on.
- **Offline Nanite displacement maps** (`FMeshNaniteSettings::DisplacementMaps`). Whether the
  displaced surface reaches the LOD used for complex collision was not traced through the mesh
  build: compare the collision view with the lit view on such an asset.
- **Editor Python.** `GetHeightAtLocation` has no Python wrapper. The reflected trace is
  `UKismetSystemLibrary::LineTraceMultiForObjects` (class exposed to Python as `SystemLibrary`);
  its Python call shape and how the returned hit exposes its component were not run here.

## Source (UE 5.9)

- `Engine/Source/Runtime/Landscape/Classes/LandscapeProxy.h:1101` — `GetHeightAtLocation`;
  `CollisionMipLevel`:848, `SimpleCollisionMipLevel`:852, `BodyInstance`:856,
  `bBakeMaterialPositionOffsetIntoCollision`:870.
- `Engine/Source/Runtime/Landscape/Classes/LandscapeHeightfieldCollisionComponent.h:33` —
  `EHeightfieldSource`; `ULandscapeHeightfieldCollisionComponent`:42, `GetHeight`:361.
- `Engine/Source/Runtime/Landscape/Private/LandscapeCollision.cpp:2721` —
  `ALandscapeProxy::GetHeightAtLocation`; collision component `BlockAll` profile:2506.
- `Engine/Source/Runtime/Landscape/Private/Landscape.cpp:7345` — Nanite landscape components
  created with no collision; render component `NoCollision`:319.
- `Engine/Source/Runtime/Engine/Classes/Engine/StaticMesh.h:2247` — `GetBoundingBox`;
  `GetBounds`:2243, `LODForCollision`:1308, `ComplexCollisionMesh`:1643.
- `Engine/Source/Runtime/Engine/Private/StaticMesh.cpp:5584` — `GetBoundingBox` returns the
  extended bounds; `GetPhysicsTriMeshDataCheckComplex`:9922.
- `Engine/Source/Runtime/Engine/Private/StaticMeshActor.cpp:34` — `BlockAll` profile on a static
  mesh actor.
- `Engine/Source/Runtime/Engine/Classes/Engine/EngineTypes.h:3287` — `FMeshNaniteSettings`
  (`bEnabled`:3293, `DisplacementMaps`:3389); `FDisplacementScaling`:3474.
- `Engine/Source/Runtime/Engine/Public/Materials/Material.h:589` — `bEnableTessellation`;
  `DisplacementScaling`:505.
- `Engine/Source/Runtime/Engine/Private/Rendering/NaniteResources.cpp:811` — displacement range
  from `Center` and `Magnitude`.
- `Engine/Source/Runtime/Engine/Classes/Engine/World.h:2226` — `LineTraceMultiByObjectType`.
- `Engine/Source/Runtime/Engine/Public/CollisionQueryParams.h:510` —
  `FCollisionObjectQueryParams(ECollisionChannel)`.
- `Engine/Source/Runtime/Engine/Classes/Engine/HitResult.h:228` — `FHitResult::GetComponent`;
  `ImpactPoint`:54.
- `Engine/Source/Runtime/Engine/Classes/Engine/EngineBaseTypes.h:1033` — collision view modes.
- `Engine/Source/Runtime/Core/Public/Math/TransformVectorized.h:52` — scale, rotate, translate
  order.
- `Engine/Source/Runtime/Engine/Classes/Kismet/KismetSystemLibrary.h:1414` —
  `LineTraceMultiForObjects`; `ScriptName="SystemLibrary"`:102.
- `Engine/Source/Editor/FoliageEdit/Private/FoliageEdMode.cpp:270` — the Foliage tool's
  landscape filter.
