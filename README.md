<!-- fiesta-world-snapshot -->
# FiestaSMP Nether

The Nether dimension of the main survival world. Restore it alongside the matching Overworld.

## Latest documented snapshot

- Release `snapshot-2026-12-21-1`
- Captured 2026-12-21 14:44 IST

The date and release tag identify the saved files in this snapshot.

## Matching world releases

Use the same snapshot tag for all three survival dimensions. The maintenance world is a separate save.

- [world](https://github.com/open-fiestasmp/world/releases/tag/snapshot-2026-12-21-1)
- [world-nether](https://github.com/open-fiestasmp/world-nether/releases/tag/snapshot-2026-12-21-1)
- [world-the-end](https://github.com/open-fiestasmp/world-the-end/releases/tag/snapshot-2026-12-21-1)
- [world-maintaince](https://github.com/open-fiestasmp/world-maintaince/releases/tag/snapshot-2026-12-21-1)

## Download and restore

1. Open the release above and download **Source code (zip)**. Extract the ZIP. GitHub adds a wrapper folder, so use the files inside it. Leave enough disk space for both copies.
2. Stop the destination server and back up its existing worlds. Use a compatible Minecraft version.
3. For Paper, place the Overworld files in the main world folder. Place `DIM-1` from the Nether archive in `world_nether` and `DIM1` from the End archive in `world_the_end`. Keep each dimension folder intact. Remove a stale `session.lock` only while the destination is stopped.
4. For Java single-player, use the Overworld as the save. Copy `DIM-1` and `DIM1` from the matching archives into the save, keeping the Overworld's `level.dat`.
5. Start the destination and check its log and the world before inviting players. Restore the maintenance archive into its own world folder if needed.

## Snapshot notes

The snapshot contains files saved on disk. Changes still in memory at capture time may be missing. Runtime WorldTier access markers are excluded. A downloadable release alone does not confirm that a full restore has been tested. Public snapshots omit dedicated player-data folders; older releases may contain them.

FiestaSMP is a community project and is not affiliated with Mojang or Microsoft. Minecraft is not included with this archive.
