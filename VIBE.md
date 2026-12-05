# jellyfin-ffmpeg for Vibe (no fdk-aac)

This branch is Jellyfin's [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg) at tag `v8.1.3-2`, built
without the Fraunhofer FDK AAC library (libfdk-aac). Vibe bundles these builds.

Why: fdk-aac's licence is not compatible with the GPL, so a GPL build of FFmpeg that includes it may not be
redistributed. Vibe never uses fdk-aac: it encodes AAC with FFmpeg's built-in `aac` encoder, which this build keeps.

Changes from Jellyfin's tag, and nothing else:

- `builder/scripts.d/50-fdk-aac-stripped.sh` removed (Linux portable builds).
- `msys2/PKGBUILD/40-mingw-w64-fdk-aac` and the `--enable-libfdk-aac` lines in `msys2/build*.sh` removed (Windows builds,
  the clang builds Vibe ships), and the fdk-aac step in `docker-build-win64.sh` (Jellyfin's older, unused mingw path).
- `--enable-libfdk-aac` removed from `debian/rules` and the fdk-aac build step from `docker-build.sh` (Debian packages).
- Marked as modified: version `8.1.3-2+nofdk1` in `debian/changelog` (the package and archive names), and
  `--extra-version=Jellyfin-nofdk`, so `ffmpeg -version` shows it.
- Jellyfin's `build.yaml` and `publish.yaml` removed: they publish to Jellyfin's own servers.
- `.github/workflows/vibe-release.yaml` added. It runs Jellyfin's own build workflows, checks that no build contains
  fdk-aac, and publishes the Windows x64, Linux x64/arm64 portable builds and Debian bookworm packages as one release.

To make a release, run the "Vibe release (no fdk-aac)" workflow by hand with a new tag such as `v8.1.3-2-nofdk1`.
If the builds succeed but publishing fails, run it again with `builds_from_run` set to that run's id to publish its
builds without building again. That works only while the workflow file is unchanged since that run: GitHub's
Actions token may not tag a commit whose workflow files differ from the branch's. Otherwise publish by hand
(`gh release create`) with the files and SHA256SUMS the check step printed, as for `v8.1.3-2-nofdk1`.
The source of a release is this branch's commit it names, plus the library sources its build scripts download at
the versions they pin.
To move to a newer Jellyfin version, rebase this branch onto that tag and make the same changes.
