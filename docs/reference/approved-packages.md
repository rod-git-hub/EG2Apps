# Approved packages

Only packages listed here may appear as **direct** dependencies in any `package.json` in this repo.
`scripts/check-approved.mjs` enforces this list in CI and in `npm run check`. To add or upgrade a package: re-run
the checks below, update this file in the same commit, and get the maintainer's approval for anything new.

**Approved:** 2026-10-21; Even CLI 0.2.0 on 2026-10-26; Vite 8.3.5 on 2026-11-01; Vite 8.3.6 on 2026-11-29; Vite 8.3.8 on 2026-11-30; Vite 8.4.0 and @types/node 24.19.4 on 2026-11-30; Vite 8.4.3 and @types/node 24.19.5 on 2026-12-21; Even CLI 0.3.1 on 2026-12-22.

**Checks for every direct package** (npm registry metadata, read 2026-10-21):
- trusted publisher (the organisation's own npm accounts)
- registry signature, and provenance where offered
- no install scripts
- few dependencies
- release at least 2 days old while developing, 7 days for anything shipped (`min-release-age` in `.npmrc`)
- no open advisory for the version (`npm audit`, and the package's own GitHub advisories)

| Package | Approved version | Where | Role | Publisher | Released | Provenance | Install scripts | Direct deps | License |
|---|---|---|---|---|---|---|---|---|---|
| `@evenrealities/even_hub_sdk` | 0.0.16 | `apps/eg2notes` (runtime) | Even Hub SDK: glasses display, input, storage. **The only package that ships to the phone.** | Even Realities | 2026-09-24 | No (signed) | None | 0 | MIT |
| `@evenrealities/even_hub_sdk` | 0.0.16 | `apps/eg2presentation` (runtime) | same | same | same | same | same | same | same |
| `@evenrealities/even_hub_sdk` | 0.0.16 | `packages/shared` (runtime) | same (the shared glasses code) | same | same | same | same | same | same |
| `@evenrealities/evenhub-cli` | 0.3.1 | `apps/eg2notes` (dev) | QR sideload, `.ehpk` packaging (its app-management commands need a login: not used) | Even Realities | 2026-12-04 | No (signed) | None | 0 (8 bundled inside it) | `UNLICENSED` in its metadata (dev tool, never shipped) |
| `@evenrealities/evenhub-cli` | 0.3.1 | `apps/eg2presentation` (dev) | same | same | same | same | same | same | same |
| `@evenrealities/evenhub-simulator` | 0.9.5 | root (dev) | Desktop simulator (native binary via a platform package) | Even Realities | 2026-09-01 | No (signed) | None | 0 (+6 optional platform binaries) | MIT |
| `vite` | 8.4.3 | root (dev) | Dev server with hot reload, production build | Vite team | 2026-12-14 | **Yes** | None | 5 (+1 optional) | MIT |
| `typescript` | 7.0.2 | root (dev) | Type checking (`tsc --noEmit`) | Microsoft | 2026-07-08 | No (signed) | None | 20 platform binaries (optional) | Apache-2.0 |
| `@types/node` | 24.19.5 | root (dev) | Type definitions for Node 24 built-ins (tests and scripts) | DefinitelyTyped | 2026-12-10 | No (signed) | None | 1 | MIT |

## Notes

- **Vite advisories (2026-12-21):** none affects 8.3.5, 8.3.6, 8.3.8, 8.4.0 or 8.4.3 (nor Rolldown 1.4.0, postcss 8.5.35 or @types/node 24.19.5). The three of 2026-10-06 were fixed in 8.3.3;
  GHSA-8g5g-mxqh-grgj (2026-10-21) affects Vite 6.4.4 only. Moving from 8.3.4 to 8.3.5, 8.3.6 and 8.3.8 didn't change
  either built app (byte-identical `.ehpk` files).
- **Rolldown** (Vite's bundler, an indirect dependency) is a native program built per processor. **Rolldown 1.2.18
  crashes ("Illegal instruction") on processors without AVX2** (for example Intel Xeon chips from before 2013); 1.2.16,
  1.2.19, 1.3.2 to 1.3.4 and 1.4.0 run there. Vite 8.4.3 needs Rolldown 1.4.x; the lockfile holds 1.4.0 (and postcss
  8.5.35), the newest that were at least 7 days old on 2026-12-21. Vite 8.4.0 changes how the minified bundle is
  written (renamed identifiers, folded functions; same behaviour, about 60 bytes smaller), so the built apps differ
  from builds made with 8.3.x. Vite 8.4.3 (Rolldown 1.4.0) changes one more byte in each app (`parseInt(x)/1` is
  written `+parseInt(x)`: the same value). CI's
  machines have AVX2 and wouldn't notice: after a Vite or Rolldown update, run `npm run check:all` on your own machine
  too. 1.2.19 also lists an optional WebAssembly build (6 more packages, two of them betas) that npm installs only on
  WebAssembly platforms, never on x86-64.
- **The Even CLI (moved from 0.1.14 to 0.2.0 on 2026-10-26, to 0.3.1 on 2026-12-22):** it sits in each app's workspace, where its `pack` and
  `qr` commands run. 0.1.14 needed TypeScript `^5` as a peer (a nested 5.9.3 next to the root's 7); 0.2.0 has no
  dependencies, so 62 packages left the lockfile. The catch: its 8 dependencies are now bundled inside it, so
  `npm audit` can't check them (it's Even's own tool and never ships to the phone). The same build packs
  byte-identical `.ehpk` files with 0.1.14 and 0.2.0 (sha256 compared). Its new commands (upload, promote, testers…)
  need `evenhub login`; we don't log in on the development machine: uploads happen in Even's portal.
  0.3.0 and 0.3.1 only add checks for widgets, which these apps don't have; `pack` and `qr` have the same options, and
  0.2.0 and 0.3.1 pack byte-identical `.ehpk` files.
- **postcss** (an indirect dependency, through Vite) is no longer pinned: 8.5.32 passed the 7-day rule, so the
  `overrides` entry in the root `package.json` came out on 2026-11-04. The lockfile holds the exact version. The
  built apps didn't change (byte-identical `.ehpk` files). If a brand-new indirect release ever fails
  `npm run check:release`, hold it back the same way until it's 7 days old.
- **Built-in instead of packages:** tests (`node:test`), TypeScript execution in tests (Node 24 type stripping),
  scans and checks (Node built-ins only).
- **First install (2026-10-21):** 87 packages, 0 vulnerabilities, 84 verified registry signatures (39 with
  provenance; the other 3 entries are this repo's own workspaces). Every package comes from `registry.npmjs.org`;
  none runs an install script (`fsevents` declares one but is macOS-only and isn't installed on Linux).
