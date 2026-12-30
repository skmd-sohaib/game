# Technical Architecture

## Intended stack

- React, TypeScript and Vite for the application shell and UI.
- Three.js with React Three Fiber for 3D rendering.
- Drei for selected rendering helpers where appropriate.
- Rapier for physics and collision.
- Zustand or the existing project state solution for shared game state.
- IndexedDB for persistent local game saves.
- Service worker and Web App Manifest for PWA functionality.

Do not add a library if the repository already has an equivalent solution. Check `package.json` and the current implementation first.

## Architectural boundaries

### Application and UI
Responsible for menus, HUD, settings, inventory presentation and accessibility.

### Game runtime
Responsible for the active scene, update loop, player control and coordination of gameplay systems.

### Rendering and world
Responsible for scene graph, terrain, materials, lighting, environment and asset loading.

### Physics
Responsible for collision bodies, character grounding and physical interactions.

### Gameplay systems
Responsible for inventory, interaction, survival rules and mission progression.

### Persistence
Responsible for versioned, validated save data and recovery from invalid saves.

### PWA
Responsible for installation, application-shell caching and explicitly selected game asset caching.

## Data flow

Input -> player controller -> physics / movement -> game state -> UI updates.

Interactions -> interaction system -> inventory / mission system -> save manager.

Rendering reads current game state but should not cause expensive React re-renders every frame.

## Performance principles

- Keep high-frequency transforms in the game runtime or refs.
- Use instancing for repeated vegetation and props.
- Use LOD and frustum culling.
- Compress textures and geometry where practical.
- Limit real-time shadows and expensive transparent effects.
- Dispose of unused GPU resources.
- Load large assets progressively.
- Provide quality settings for lower-powered devices.

## Persistence and offline

The service worker should cache the app shell and a deliberately selected set of initial mission assets. Do not precache the entire game world by default. Save data should be versioned in IndexedDB and validated when restored.

## Error handling

Show clear loading and failure states. If an optional asset fails, use a deliberate fallback. Never silently report a save or mission action as successful when it failed.
