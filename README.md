# MCLE-Fossils-mod-port-# Fossils Legacy TU19 Scaffold

This is a **recreated scaffold package** for a Minecraft Legacy Edition TU19-style dinosaur mod.

Important:
- This is **not an official TU19 SDK build**.
- It is a **starter code package** designed to be forked into your own Legacy mod project.
- The APIs here are intentionally generic because exact TU19 private/internal modding APIs are not publicly documented.

## Included
- 3 dinosaur entity stubs: T-Rex, Triceratops, Velociraptor
- fossil ore worldgen stub
- simple DNA -> egg crafting/system stub
- spawn registration stub
- texture/model placeholders
- one central mod entry file

## Suggested next steps
1. Replace the placeholder engine includes with your own Legacy Edition headers.
2. Map `Legacy*` helper calls to your engine's entity/block/item registration system.
3. Import textures/models into your actual asset pipeline.
4. Tune spawn rules and balance.

## Files
- `FossilsLegacy.mod` - package metadata
- `include/LegacyAPI.h` - compatibility shim / TODO header
- `entities/*.cpp` - dinosaur scaffolds
- `worldgen/FossilOre.cpp` - fossil ore generation stub
- `systems/DNASystem.cpp` - basic fossil-to-DNA-to-egg flow
- `items/SpawnEggs.cpp` - egg registration stub
- `ModMain.cpp` - startup/registration entry point

## Known limitations
- Placeholder assets only
- Not compiled/tested against a real TU19 toolchain
- Behaviors are intentionally minimal for stability
