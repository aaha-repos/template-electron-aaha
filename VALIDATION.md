# Template v3 validation

## Stack update — 2026-11-29

- On Fedora 45 x86_64, `npm ci` and `npm run check:template` succeeded. `npm test` passed **40/40** tests with a temporary Minisign 0.12 executable supplied on `PATH`.
- The full `npm audit --audit-level=high` gate passed with **0 high/critical and 6 moderate affected-package entries**, all propagated from the remaining minimatch advisory.
- A disposable configured app completed `bash build.sh` on Fedora 45 x86_64. It produced exactly one AppImage, and the generated SHA-256 manifest verified successfully. Its `BUILDINFO.json` recorded Electron 44.11.6, Chromium 152.0.7977.169, bundled Node 24.22.3 and electron-builder 26.18.1.
- [GitHub-hosted Ubuntu 24.04 validation](https://github.com/aaha-repos/template-electron-aaha/actions/runs/46367861221) passed `npm ci`, `npm run check:template`, `npm test`, and `npm audit --audit-level=high` for the stack update.

No signed release, installed-app GUI, or real-service flow was validated for this update. A local Podman Ubuntu container was unavailable. The Fedora packaging check does not establish compatibility on other supported hosts.

## Historical validation — 2026-10-08

The checks below apply to the versions pinned on 2026-10-08. See [current dependency validation](DEPENDENCIES.md) for the updated pins and audit result; these historical checks do not establish build or runtime validation of the later update.

- Exact Node 24.21.0 / npm 11.19.0; Electron 44.7.0 / builder 26.17.0. Configuration, all JavaScript checks and each shell's individual syntax check passed.
- Disposable tests cover helper substitution/links/privileged-mode leftovers, staging replacement, authenticated and explicit unsigned installs, signatures/wrong keys/metadata/checksum changes, ambiguous artifacts, extraction failure, receipt/marker rejection, XDG migration, preservation/purge, aliases, exact origins and requester identity, generated defaults and release guards. Inert launcher unit fixtures control the namespace probe; real live checks remain separate. A fake sudo executable fails if invoked; tests never use real sudo or wallet data.
- A synthetic configured application completed a clean non-publishing AppImage build. Its signed image installed from the authenticated payload without source-side icons or the unpacked build tree. Packaged native fuse inspection confirmed RunAsNode, Node options and Node inspection disabled, ASAR-only loading enabled, and cookie encryption unchanged.
- Live development, installed and direct AppImage renderers passed: renderer PID namespace depth exceeds the browser's; `NoNewPrivs=1`, seccomp mode 2, and two seccomp filters versus the browser's one. These compare against the surrounding execution environment rather than mistaking its inherited filtering for Chromium's sandbox.
- Both double- and single-dash unsafe switches are refused across development, installed, direct AppImage and native entry points before any hostname audit request. Simulated namespace failure makes the AppImage's unsandboxed fallback fail closed.
- One fresh independent bypass/regression review identified a source-side icon dependency and a single-dash Chromium switch bypass. Both were confirmed and corrected; focused regression tests passed. The reviewer found no surviving original privileged helper promotion route.
- Unsigned metadata collection was exercised with Minisign absent from PATH and records a null signer; signed workflows explicitly require an unencrypted CI key and fail noninteractive signing errors.
- The high audit gate passes; eight moderate build-dependency entries remain. See `DEPENDENCIES.md` for dated paths and limits.

Scope limits: no real Proton accounts, funds or signed-in service sessions were used. Authentication, service-specific permissions, clipboard, downloads, notifications and owner-managed rollout remain per-app acceptance work. Source history and existing release assets remain immutable. Successful remote release publication is reported separately from these local checks.
