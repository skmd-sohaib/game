# Gameplay Systems

This document describes intended gameplay behaviour. Match implementation details to the current source code and update this document when systems change.

## Movement

- Walk, run, sprint, crouch and jump where supported by the current build.
- Use acceleration and deceleration to avoid abrupt movement.
- Prevent the player from passing through solid geometry.
- Keep camera collision and ground detection stable.
- Provide touch controls that do not obscure important gameplay.

## Interaction

Interactable objects should show a contextual prompt when the player is within range and facing the object. Interaction must validate range and object state rather than relying only on UI visibility.

## Inventory

Items should have stable identifiers, display names, categories and stack rules. The UI must reflect the actual game inventory state. Prevent duplicate pickup exploits and handle full inventory cases clearly.

## Survival

Health, hunger, thirst and stamina should have understandable rules and visible feedback. Balance values so the first mission is forgiving. Avoid punishing the player without communicating why.

## Mission: The Silent Morning

Suggested objective sequence:

1. Wake up and learn movement.
2. Find the backpack.
3. Collect water.
4. Search the abandoned vehicle.
5. Explore the settlement.
6. Find fuel.
7. Restore the generator.
8. Reach the radio tower.
9. Complete the connection puzzle.
10. Receive the radio transmission.

Mission state must persist across reloads if save support is implemented.

## Save system

Save only serializable gameplay data: player transform, inventory, survival values, mission progress and relevant world-state flags. Do not serialize live Three.js objects or physics handles. Validate save data when loading and provide a safe fallback for corrupted or outdated saves.
