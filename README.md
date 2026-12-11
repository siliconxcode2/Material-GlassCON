# Material GlassCON

Glass design systems for Android, built on Material 3 Expressive and Jetpack Compose.

GlassCON keeps M3 Expressive's shapes, HCT dynamic color and spring motion, and replaces its flat surfaces with glass. It ships five design variants. An app can include several, but only one is active at a time.

| # | Variant | Status |
|---|---|---|
| 1 | Liquid Glass | Phase 1 of 7 done (study and spec) |
| 2 | Frosted Chrome | planned |
| 3 | Acrylic | planned |
| 4 | Glassmorphism | planned |
| 5 | Glossy Glass | planned |

Minimum Android version is 8.0 (API 26). Effects render with AGSL on Android 13 and up, and with an OpenGL ES engine on Android 8 to 12.

## Liquid Glass

- [Material specification](docs/liquid-glass/spec.md): layer stack, formulas, tokens, behaviour, rendering contract.
- [Lab](docs/liquid-glass/lab/index.html): a WebGL page that renders the spec live. Open it in a desktop browser, drag the shapes and toggle each layer.

### Build plan

1. Study and spec (done)
2. Project foundation and dual rendering engine
3. Liquid shader material
4. Theme, color and motion
5. Interactive controls
6. Surfaces and navigation
7. Hardening and release

## License

Apache 2.0. See [LICENSE](LICENSE).
