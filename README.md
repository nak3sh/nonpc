# No NPC

A client-side FiveM resource for servers that want fewer ambient GTA V pedestrians and vehicles.

## Install

1. Copy the [`nonpc/`](nonpc/) directory, which contains `fxmanifest.lua`, into your server's `resources/` directory.
2. Add `ensure nonpc` to `server.cfg` and start the resource.
3. Join the development server and check ambient traffic and pedestrians in an area that normally spawns them.

The script disables listed vehicle scenarios, applies zero ambient density each frame, suppresses dispatch and clears wanted levels. It also starts a background audio scene. These settings affect ambient game systems; they do not despawn existing entities or guarantee that NPCs spawned by another resource disappear. Check for conflicts with other population, dispatch or audio resources.
