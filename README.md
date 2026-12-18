<!-- fiesta-world-snapshot -->
# FiestaSMP Nether

Latest documented snapshot `snapshot-2026-12-18-4`  
Captured 2026-12-18 18:19 IST

The Nether dimension for the main survival world.

## Matching releases

Use the same snapshot tag for each world you restore.

- [world](https://github.com/open-fiestasmp/world/releases/tag/snapshot-2026-12-18-4)
- [world-nether](https://github.com/open-fiestasmp/world-nether/releases/tag/snapshot-2026-12-18-4)
- [world-the-end](https://github.com/open-fiestasmp/world-the-end/releases/tag/snapshot-2026-12-18-4)
- [world-maintaince](https://github.com/open-fiestasmp/world-maintaince/releases/tag/snapshot-2026-12-18-4)

## Download and restore

1. Open the matching release and download **Source code (zip)**. Extract it. GitHub adds a wrapper folder. Allow enough disk space for the ZIP and extracted files.
2. Stop the destination server and back up its existing worlds. Use the Minecraft version recorded in the world data.
3. For Paper, copy the Overworld into its world folder, the Nether archive into `world_nether`, and the End archive into `world_the_end`. Keep the `DIM-1` and `DIM1` folders in their respective archives. Remove a stale `session.lock` only while the destination is stopped.
4. For Java single-player, start with the Overworld as the save. Copy `DIM-1` from the matching Nether archive and `DIM1` from the matching End archive into the save. Keep the Overworld `level.dat`.

Check the destination log and restored world before letting players in. The maintenance world is separate and can be restored into its own world folder.

## Snapshot notes

These are saved files on disk. Changes still in memory at capture time may be missing. Runtime WorldTier access markers are excluded. A release being available does not mean a full restore has been verified.

This community archive contains no server plugins or credentials. FiestaSMP is not affiliated with Mojang or Microsoft, and this archive does not include a Minecraft license.
