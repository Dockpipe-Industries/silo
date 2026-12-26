# Silo

Silo is a standalone PipeLang package under development for running isolated
workloads. The first goal is a local Linux workload with explicit resource
limits, cancellation and cleanup. Applications choose their provider.
DockPipe will be able to offer Silo alongside its existing Docker support.

[Design and evidence](docs/design.md) · [Package](packages/Silo/README.md) ·
[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

This scaffold verifies the SDK and a consumer fixture. No isolation backend,
OCI support or installable release is available yet.
