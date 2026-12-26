# Validation

CI calls the organization’s [source language policy](https://github.com/Dockpipe-Industries/.github/pull/28)
with `PipeLang, PipeView`. It checks tracked filenames, including build files.
Data, documentation and unknown extensions pass. The check cannot identify
disguised source. Keep workflow steps limited to setup and validation.

The shared file check rejects compiled binaries, vendored dependency
directories, archives (including ZIP containers) and Git blobs larger than
10 MiB. It inspects names and file headers without extracting archives.
Keep dependencies in manifests and lockfiles. The limit applies to the
tracked pointer for Git LFS files.

Use [the platform job](../.github/workflows/ci-platform.yml) to reproduce
SDK verification and model binding generation for the consumer fixture and
each package source. The package manifest pins Linux x64 for authoring.
The verified release descriptor supplies each runner's own manifest hash.
This release covers Linux and Windows x64 and ARM64, plus macOS ARM64.
Add Intel Mac for staging and master when the selected SDK ships that asset.

Queue candidates run the matrix. Documentation-only dev changes may skip
native work after path verification. The manual release workflow produces
a source archive only. No runtime or isolation tests exist yet.
