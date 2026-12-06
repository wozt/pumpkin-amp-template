# Pumpkin – Saved World for AMP

Linux x86_64 and ARM64. Based on the CubeCoders AMPTemplates Pumpkin template (MIT; original authorship retained).

Reference commit: `1c5bc8d279697a2b3043a11ae9234a93976d2f78`.

The update stages fetch the latest published binaries from wozt/Pumpkin-chunk-api. The upstream default pumpkin.toml is downloaded only if absent. Updates replace the server executable, not worlds or plugins. The AMP configuration editor may still write managed TOML settings. Back up before migration.

Import repository `wozt/pumpkin-amp-template` branch `main` into AMP. Create a disposable instance first. Do not reuse the production instance or its ports during testing.

Install MinedMap WASM separately from the locally tested build. No published MinedMap release is assumed. The declared TCP port 8100 does not configure the plugin itself: align the plugin listener and AMP port, and verify container networking. Do not expose the map publicly without appropriate access controls.

The native AMP FetchURL mechanism does not explicitly verify checksums.sha256 in this template. For production, verify the release checksums independently before installation; verify update behavior on a disposable instance. No live AMP testing has been performed by the generator.
