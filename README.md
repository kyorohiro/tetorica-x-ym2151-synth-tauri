# Tetorica X FM2151 Synth for Desktop

Play the YM2151 and MSM6258, inspect their voices, and edit JavaScript performances while they play. The Tauri app embeds the X FM2151 browser release and uses the system save dialog for Cassette and OPM exports. The FM and ADPCM engines are bundled. The player accepts VGM/VGZ and MDX/PDX. Monaco completion uses the browser app’s CDN and falls back to the text editor offline.

## Local development

Install Node.js, Rust and the Tauri 2 build prerequisites for your OS, then run:

```sh
npm ci
npm test
npm run dev
```

On macOS, build the local app with `npm run build -- --bundles app -- --locked`. The output is in `src-tauri/target/release/bundle/macos/`. Use `sh deploy_mac.sh` with your signing and notarization environment for distribution. The Build Desktop workflow builds Windows NSIS, Linux DEB/AppImage and macOS installers.

## Updating the embedded release

In hello_ymfm, run `sh scripts/package_itch_x_fm2151_synth.sh VERSION`. Here, run `npm run import:release -- /path/to/tetorica_x_fm2151_synth_VERSION_itch.zip --version X.Y.Z`, followed by `npm test`. The archive and file hashes are recorded in release.lock.json.

Run `cargo test --locked --manifest-path src-tauri/Cargo.toml` to test native exports. On a graphical desktop, run `cargo run --release --locked --features custom-protocol --manifest-path src-tauri/Cargo.toml --example webview_smoke` to verify startup and nonzero output from both sound chips in a Tauri window.
