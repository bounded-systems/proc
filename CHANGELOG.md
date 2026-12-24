# @bounded-systems/proc

## 0.2.5

### Patch Changes

- c95f03f: Publish from CI again, so the JSR release carries provenance; 0.2.4 was published without it. No code change.

## 0.2.4

### Patch Changes

- 8657d41: Stop exporting `procRequestSchema`. `ProcRequest` is now written out with the same fields, so no zod type reaches the public API and JSR can read its types directly. `localProcExecutor` still checks each request against the schema.

## 0.2.3

0.2.1 and 0.2.2 were tagged but never published. This release carries their changes.

### Patch Changes

- da2e674: Document the full public API (tagged as 0.2.1).
- ab84048: Pin `@bounded-systems/env` to `^0.2.0` and `@bounded-systems/policy` to `^0.2.1` (tagged as 0.2.2).
- bba1a43: Bring `bun.lock` in line with those pins.

## 0.2.0

### Minor Changes

- 37b0b70: Make the Tier-1 packages publish-ready as standalone packages.

  For each of `auth`, `host`, `proc`, and `surface-sync`: drop `private`, add the publish metadata (MIT license, repository/homepage/bugs, keywords, `files`, `publishConfig`) and a dist build (`tsconfig.build.json` + `build`/`prepublishOnly` scripts; `exports` resolve `bun`→src and `types`/`import`→dist), plus a README and LICENSE — mirroring `@bounded-systems/cas`.

  These depend only on already-packaged leaves (`auth`/`host` → `env`; `proc` → `env`, `policy`; `surface-sync` → `disposition`). Each build's `tsconfig.build.json` overrides `paths: {}` so those workspace deps resolve as external dependencies (their built declarations) rather than being pulled in as source. No code changes; all four already carried extractability tests.

## 0.0.1

### Patch Changes

- Updated dependencies [2f4b731]
  - @bounded-systems/env@0.2.0
  - @bounded-systems/policy@0.2.0
