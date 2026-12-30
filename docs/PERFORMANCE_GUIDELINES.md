# Performance Guidelines

AFTER ZERO targets desktop and mobile browsers. Performance must be measured on real devices; frame-rate targets are goals, not guarantees.

## Rendering

- Use instancing for repeated trees, grass and props where suitable.
- Use LOD for distant geometry.
- Enable frustum culling.
- Limit shadow-casting lights and shadow distance.
- Avoid excessive transparency and overdraw.
- Keep material count and draw calls under control.
- Use baked or precomputed lighting where appropriate.

## Assets

- Compress geometry and textures.
- Avoid unnecessarily large texture maps.
- Load mission assets progressively.
- Use simpler collision geometry.
- Dispose of unused textures, geometries and materials.

## Mobile

- Provide low, medium and high quality settings where feasible.
- Reduce render resolution or pixel ratio on weaker devices.
- Limit expensive post-processing.
- Keep touch targets comfortably sized.
- Avoid requiring a discrete GPU.

## Measurement

Record device, browser, quality setting, scene and observed performance when reporting an issue. Test a representative low- and mid-range phone in addition to desktop.
