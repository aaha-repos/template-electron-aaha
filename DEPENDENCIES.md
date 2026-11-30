# Dependency validation

## Current lockfile — 2026-11-29

The exact pins are Node 24.22.3 / npm 11.19.1, Electron 44.11.6, electron-builder 26.18.1 and @electron/fuses 2.1.3. The committed lockfile selects undici 7.30.2 and 6.29.1 and fast-uri 3.1.9. The local AppImage build's `BUILDINFO.json` recorded Electron's bundled Chromium 152.0.7977.169 and Node 24.22.3. Ordinary builds use `npm ci`.

The live full `npm audit --audit-level=high` gate exits successfully: **0 high/critical, 6 moderate affected-package entries**. All six moderate entries propagate the [minimatch advisory](https://github.com/advisories/GHSA-g3hv-75wg-m249) through electron-builder's build dependencies, including minimatch 9.0.9 and 10.2.6. The audit tool proposes downgrading electron-builder to 25.1.0; that is not an acceptable automatic remediation. A disposable generated AppImage built on Fedora 45; see [dated validation](VALIDATION.md) for its checks and limits.

Validation and release workflows remain on GitHub-hosted Ubuntu **24.04** with Node 24.22.3; [validation CI passed](https://github.com/aaha-repos/template-electron-aaha/actions/runs/46367861221). Release jobs check for GitHub CLI **2.106.0 or newer** before tag access and log the installed GitHub CLI, ImageMagick and Minisign versions. Ubuntu 24.04's package catalog still lists ImageMagick 6.9.12.98 and Minisign 0.11; the actual runner versions are logged. [Ubuntu's ImageMagick notice](https://ubuntu.com/security/notices/USN-8859-1) lists some 24.04 fixes through ESM Apps. Exposure depends on whether an untrusted image can enter the project-controlled icon source, and these workflow checks do not establish that the runner's ImageMagick package includes those fixes. Minisign 0.11 remains a maintenance difference from upstream 0.12, not an established security finding.

Every generated application's own lockfile still needs its own audit. Electron is declared as a development dependency but its binary is shipped, so `npm audit --omit=dev` is not a sufficient shipped-runtime check.

## Historical validation — 2026-10-08

The following records the 2026-10-08 pins, findings and exposure assessment; it does not describe the current lockfile.

Pinned build environment: Node 24.21.0 / npm 11.19.0. Electron 44.7.0 embeds Chromium 152.0.7977.130 and Node 24.21.0, observed from the downloaded runtime. electron-builder 26.17.0 and @electron/fuses 2.1.3 are exact development pins. Lockfiles are committed and ordinary builds use `npm ci`.

The refreshed audit gate `npm audit --audit-level=high` exits successfully: **0 high/critical, 8 moderate affected-package entries**. These entries propagate one underlying [sprintf-js advisory](https://github.com/advisories/GHSA-hp3w-g68c-fv3c); all are development/build dependencies. The relevant path is electron-builder → app-builder-lib → @electron/get 3.1.0 → global-agent 3.0.0 → roarr 2.15.4 → sprintf-js 1.1.3. Additional builder package entries propagate the same dependency issue. No patched sprintf-js release is listed. A forced builder downgrade is not an acceptable universal remediation.

The precision parsing issue remains in sprintf-js. It needs an attacker-controlled format string to reach numeric formatting. The wrapper ships no renderer Node bridge and packages no npm runtime dependency tree; no shipped-app exploit was established. This is an exposure assessment, not a declaration that build tooling is immune.

A targeted compatible lockfile update selected http-cache-semantics 4.3.0 through cacheable-request's existing range: electron-builder → app-builder-lib → @electron/get 3.1.0 → got 11.8.6 → cacheable-request 7.0.4 → http-cache-semantics 4.3.0. npm no longer flags this node, but the [cross-user cached-response advisory](https://github.com/advisories/GHSA-ch52-4w7c-c8xp) still lists no patched version. A version outside the database range alone does not prove the security defect fixed. The wrapper does not implement a shared multi-user HTTP cache; this library is in build/download tooling. A synthetic library probe confirmed the max-stale behavior remains in 4.3.0: a shared response with Set-Cookie yielded maxAge=0 while a large max-stale directive was accepted without revalidation. The build downloader forwards got options without enabling its HTTP cache by default; got's default cache is undefined. This does not demonstrate a cross-user cache in this template. Treat the library issue as unresolved and continue tracking upstream resolution.

Every generated application's actual refreshed lockfile needs its own audit. Historical zero-finding statements in immutable release notes describe older runs, not this result. Build metadata records actual runtime, tool, runner and packaging-binary versions/digests; locked dependencies do not guarantee bit-for-bit identical artifacts.
