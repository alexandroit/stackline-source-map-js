# Stackline changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `terser` 5.51.4 (CVE-2026-140012).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 1).

## 1.0.5 - 2026-11-04

- Make npm select the Stackline README by giving upstream documentation a distinct filename.
- Check the README selected by the actual npm publication parser before release.

## 1.0.4 - 2026-11-04

- Publish the Stackline README with the correct package version.
- Preserve the original upstream README separately; runtime files remain unchanged.
- Verify the README inside the exact npm artifact before publication.

## 1.0.3

- Replace Webpack 1 with Webpack 5, update documentation tooling, and remove the unused local publishing helper. Preserve the existing runtime security patches and all regression tests.
- Publish accurate development dependency metadata and use patched Node.js 24.22.2 in CI.

## 1.0.0

- Adopt maintenance from `source-map-js@1.2.1` with preserved source history and license.
- Reject invalid indexed-map offsets and mappings outside the generated content before SourceNode line padding (upstream reports 76/77). The regression preserves valid indexed-map text.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.

URL parsing, data URL detection, and trailing-slash handling now avoid overlapping regex backtracking, with differential URL fixtures and large-input regressions.
