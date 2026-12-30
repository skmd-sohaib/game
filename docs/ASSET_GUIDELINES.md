# 3D and Media Asset Guidelines

## Preferred formats

- 3D models: GLB / glTF
- Textures: WebP, KTX2 or another format already supported by the project
- Audio: compressed browser-supported formats such as OGG or MP3, subject to browser support
- Source files: include only when useful and appropriately licensed

## Asset quality

- Use sensible real-world scale.
- Keep topology and materials efficient.
- Prefer PBR materials.
- Create collision meshes that are simpler than visual meshes.
- Use LODs for large or repeated assets where practical.
- Avoid huge texture maps without a clear visual need.
- Test assets on mobile hardware.

## Naming

Use descriptive lowercase names with hyphens, for example:

- `abandoned-shop-exterior.glb`
- `ranger-cabin-interior.glb`
- `forest-ground-albedo.webp`
- `radio-static.ogg`

## Required submission information

Every contributed asset must include:

- Name and purpose
- Creator
- Original source URL, if any
- Exact license and license URL
- Attribution requirements
- Modifications made
- File format and size

## Licensing

Do not submit assets ripped from other games, copyrighted music, unlicensed brand marks or assets with unclear permissions. See the repository's `ASSET_LICENSE.md`. A free download is not necessarily free to redistribute.
