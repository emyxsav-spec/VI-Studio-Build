# VI Studio Build

Experimental Windows x64 build infrastructure for the VI Studio launcher and Riptide Home Studio extension. Independent community project, not affiliated with Rockstar Games, Take-Two or NVIDIA.

## Current status
- Riptide V57 uses the pinned upstream Riptide 1.5.6 commit aae539fdd650d60de25a70258be27c0e8875ed30.
- The build workflow applies the experimental patch and checks the resulting x64 binary.
- A successful compilation is not a game compatibility test. The initial CI run has not yet produced a usable binary.
- No official public release is ready.

## Build and review
1. Open Actions → Compiler Riptide V57 → Run workflow (main).
2. Inspect the result, download the artifact and test it in a compatible story-mode installation.
3. Review upstream licenses and distribution rights.
4. Run Prepare reviewed Riptide release with the successful run ID and a new tag, e.g. riptide-v57.1-beta.1.
5. Review the draft, then publish manually only if appropriate.

The launcher scripts in `launcher/` are intended for local use by VI Studio V57. They download a published V57 beta and verify the archive and binary SHA-256 before asking for installation. The existing mod is backed up; the restore command is retained. No compiler is needed on the player's PC. This integration is not yet tested on Windows.

## Public distribution policy
Keep game binaries, proprietary assets, leaked material, caches, personal configs, credentials and saves out of this repository and its releases. Only distribute original code and third-party components with documented permission, notices and licenses. Upstream Riptide: https://github.com/Dev-gu/Riptide. The upstream license is included in build artifacts. Do not promise universal compatibility.

## Future launcher releases
Separate stable launcher tags (`studio-vX.Y.Z`) from experimental mod tags. Publish a small verified update package, changelog, compatibility notes and SHA-256. A local updater should stage downloads, verify authenticity/integrity, back up only modified launcher files, run the WPF self-test and roll back on failure. Never overwrite user game files, shaders, saves, or engine installations. Public stable updates should use signed packages/manifests; SHA-256 alone is not a publisher signature. The full launcher release/update pipeline remains to be implemented and tested.
