# Dog's companion app

Bonnie Vision is a Raspberry Pi 5 application that watches a dog through an attached camera and exposes a secured REST API for triggered video clips and snapshots, with room for future tracking and remote-control features.

## TODO

### Phase 0 — Feasibility and skeleton
- [ ] Verify OV5647 detection and supported modes through `libcamera`/`rpicam` on Trixie
- [ ] Benchmark sustained 1080p30 H.264 encoding on Pi 5 (hardware vs software); record CPU, memory, thermal behavior, frame drops
- [ ] Decide encoder path; 720p30 is the fallback if 1080p30 cannot be sustained
- [ ] Scaffold CMake/C++20 project: warnings-as-errors, formatting, test harness, `FakeCamera`/`FakeEncoder`
- [ ] Build Docker aarch64 Trixie cross-toolchain/container and verify a test binary runs on the Pi
- [ ] Draft daemon config schema and OpenAPI contract

### Phase 1 — Capture pipeline
- [ ] `ICamera` interface and `LibcameraCamera` implementation with configurable resolution/fps
- [ ] `IVideoEncoder` interface and H.264 encoder with keyframe interval (1s target)
- [ ] Pipeline fan-out, bounded queues, backpressure, latest-frame access
- [ ] Host-runnable unit tests using fakes

### Phase 2 — Ring buffer, clips, snapshots
- [ ] Keyframe-aligned in-memory ring buffer with 45s default duration and configurable memory cap
- [ ] Clip coordinator: 30s pre-roll + 30s post-roll, per-request overrides, early stop, safe concurrent triggers
- [ ] MP4 muxing with atomic temp-to-final rename, metadata sidecar, crash-time temp cleanup, disk-full handling
- [ ] 1080p JPEG snapshot capture and deletion
- [ ] Tests for buffering, timing, cancellation, memory caps, and error paths

### Phase 3 — REST API and security
- [ ] Endpoints: `GET /status`; clip trigger/stop/list/get/download/delete; snapshot create/download/delete
- [ ] HTTPS server with bearer-token auth; constant-time comparison; non-loopback binding requires TLS and auth
- [ ] Self-signed certificate generation with fingerprint output, systemd credential delivery, root-only secret files
- [ ] Auth-failure rate limiting, request size limits, safe ID/path validation, secret redaction in logs
- [ ] Pluggable authentication layer prepared for future mTLS
- [ ] Provisioning script for token, certificate, permissions, and directories
- [ ] OpenAPI docs and `curl` examples
- [ ] Integration tests for API endpoints and negative authentication tests

### Phase 4 — Deployment
- [ ] Hardened `systemd` unit: dedicated user, `video` group, credential injection, `NoNewPrivileges`, `ProtectSystem`
- [ ] Docker cross-build and deploy scripts with version stamping
- [ ] Installation documentation and smoke test on the Pi
- [ ] 24-hour soak test: sustained capture, repeated triggers, thermals, memory growth, disk behavior

### Future backlog
- [ ] mTLS local CA, client certificate enrollment, rotation, and revocation
- [ ] SQLite event logging and event API
- [ ] ML consumer: dog detection/tracking and generated events
- [ ] Low-latency live preview/streaming
- [ ] Motor control module: camera movement, treat dispenser, with hardware safety limits
- [ ] Go/web/mobile clients and device pairing
- [ ] Retention policy and optional arm64 runtime container
