# Silo design and evidence

Silo will offer native isolation to PipeLang applications. A local workload
must run without Docker, DockPipe, a broker or a permanent management service.
During the PipeLang port, DockPipe should offer Docker and Silo as explicit
choices. Keep existing Docker configurations working. A missing capability
must fail before launch. Never silently change providers or run unconfined.

## What we can reuse

These development snapshots guide design. Verify each contract against the
installed, pinned SDK before declaring support.

* [PipeLang processes](https://github.com/Dockpipe-Industries/pipelang/blob/88eab9b0f40477444ffa98ddcf66595d1685ef6a/sdk/libraries/processes/README.md)
  covers literal arguments, bounded output, cancellation and managed child
  lifetimes. Retain cleanup errors separately. A child can escape a POSIX
  process group. Windows job ownership alone also falls short of isolation.
  Audit [checked interop](https://github.com/Dockpipe-Industries/pipelang/blob/88eab9b0f40477444ffa98ddcf66595d1685ef6a/docs/concepts/pipelang-c-interop.md)
  for each required ABI, lifetime and target. Track general gaps upstream.
* [Direct native fixtures](https://github.com/Dockpipe-Industries/pipelang/blob/88eab9b0f40477444ffa98ddcf66595d1685ef6a/docs/concepts/pipelang-direct-native.md)
  cover file and digest streams on Linux x64. Use typed JSON for OCI metadata.
  Verify [root containment](https://github.com/Dockpipe-Industries/pipelang/issues/299)
  and [digest portability](https://github.com/Dockpipe-Industries/pipelang/issues/340).
  Safe layer extraction, whiteouts, bounded decompression and crash recovery
  still need independent evidence. Check for existing SDK work before adding
  archive, mapping or compression dependencies.
* [PipeServe.Client](https://github.com/Dockpipe-Industries/pipeserve/blob/bad443686c23bdba2169c6416004920eaddf6b7f/docs/outbound-client.md)
  documents binary streaming, cancellation and resolved HTTPS with the DNS
  identity retained. Prove installed transport support per target. Keep OCI
  challenges, credential scope, redirect policy and digest verification in
  Silo. Never retry an uncertain write as though it failed before connection.
* [Pipe Network Protocol (PNP)](https://github.com/Dockpipe-Industries/pnp/blob/fbf0b0b611d4bf55a3a9d68a815ce3207c227aac/docs/backlog.md)
  plans identity, discovery, exact grants and a read-only preview. Keep this
  integration optional. Discovery grants no workload control. Require separate
  evidence for revocation, expired grants and uncertain remote outcomes.
  Treat packet networking and filesystem isolation as separate capabilities.
* [DockPipe Compose](https://github.com/Dockpipe-Industries/dockpipe/blob/d1ed13ec8fa6a0cbf72700d80c199b3e8c3df900/docs/runtime/compose-environments.md)
  retains project ownership, ordered files, worker pairing, inventory freshness
  and separate observation and control grants. Keep Docker Engine transport,
  Compose reconciliation, workflow policy and secret injection in DockPipe.
  Bind operations to provider, host and immutable workload ID. Replacement
  invalidates earlier grants. Never redirect an offline worker to the local host.

## Independently testable milestones

1. Prove an installed consumer can query provider capabilities and reject
   unsupported requests without side effects. Specify resource ownership,
   cancellation, cleanup and observable terminal states before freezing an API.
2. Qualify one unprivileged Linux workload from a local root filesystem.
   Verify namespace isolation, cgroup v2 limits, mount boundaries, denied
   privileges, log bounds and teardown after partial failure on disposable hosts.
3. Add content-addressed OCI storage and registry access. Test malformed layers,
   digest mismatch, interrupted downloads, offline reuse and concurrent readers.
4. Exercise the same lifecycle in DockPipe with explicit provider selection.
   Retain Docker, Compose, logs, exec, terminal, cancellation and remote worker
   regression cases. Verify a rejected Silo request never starts Docker.
5. Qualify optional networking and PNP independently. Evaluate macOS guests
   and Windows native and guest support against explicit host and image
   combinations. Publish measured startup, memory, storage and cleanup costs
   with reproducible fixtures before claiming parity. Add CLI examples and
   installed consumer tests before release.
