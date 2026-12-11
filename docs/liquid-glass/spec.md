# GlassCON Liquid Glass: material specification

Variant 1 of Material GlassCON. Phase 1 deliverable (study and spec).

Status: draft v0.1, 2026-12-11. Values marked "start" are first guesses that Phase 2 and Phase 3 will tune on real hardware.

## 1. Scope

This document defines the Liquid Glass material for Jetpack Compose: what it looks like, how it behaves, which tokens control it, and what each rendering engine has to produce. Everything later (shaders, components, theme) is built against this document. If code and spec disagree, fix one of them in the same change.

Liquid Glass is one of five GlassCON variants. An app can ship several variants, but only one is active at a time. Shape, color and motion come from Material 3 Expressive (M3E). This variant changes the material only.

Platform floor is Android 8.0 (API 26). Two engines produce the same image:

| API level | Engine | Notes |
|---|---|---|
| 33 and up | AGSL engine | `RuntimeShader` + `RenderEffect` |
| 26 to 32 | GL engine | OpenGL ES 3.0, GLSL port of the same shader |
| any | Fallback | Solid M3 tonal surface, same shape and motion |

## 2. Reference study

We studied Apple's Liquid Glass (introduced June 2025) as a reference for principles. The points below come from Apple's public material (WWDC25 session 219 "Meet Liquid Glass", the HIG Materials page and the June 2025 newsroom post). GlassCON takes the optical ideas and writes its own implementation, tokens and naming on top of M3E. We don't reuse Apple's assets, icons or API names.

### 2.1 What we observed

1. Lensing is the main visual signature. The material defines its own edge by bending and concentrating the light behind it, where older blur materials only scattered it. With no visible border, you still see the shape because the content near the edge is pulled and curved.
2. The material is adaptive. Tint, dynamic range and shadow strength change continuously with what is behind the glass, so controls stay legible while letting as much content through as possible. When text scrolls underneath, the shadow gets stronger to separate the layers.
3. It has two variants. Regular blurs the backdrop and adjusts its luminosity, and is meant for text-heavy places (alerts, sidebars, popovers). Clear is much more transparent, keeps the content visible, and needs a dimming layer behind it to stay readable.
4. Specular highlights react to motion. Light catches the rim and moves when the device moves.
5. Shadows behave like light passing through glass. Stronger lensing gives deeper shadows, and some light bleeds into the shadow, so it is tinted by the backdrop and isn't a flat gray.
6. It materializes instead of fading. On appear and disappear, the light bending and lensing are animated in and out, so the object never turns into a half-transparent ghost.
7. Interaction is physical. On press the control flexes and lights up from the touch point; when dragged it stretches like a gel. Nearby glass elements can merge into one shape and split apart again.
8. It lives on one layer. Glass is for the navigation and control layer that floats above content. Glass is not stacked on glass, and content itself is not made of glass.
9. Accessibility settings (reduce transparency, reduce motion, increase contrast) remove or simplify the effects.

### 2.2 Where GlassCON differs

| Topic | Reference behaviour | GlassCON Liquid Glass |
|---|---|---|
| Color | System tint | HCT dynamic color from the M3 scheme (section 7) |
| Shapes | Capsules, concentric corners | M3E shape scale and expressive shapes, all as SDFs (section 4) |
| Motion | Platform springs | M3E `MotionScheme.expressive()` springs (section 8) |
| Surfaces | Glass mostly on controls | Two tiers: calm Surface glass and full Control glass (section 5) |
| Old devices | n/a | GL engine on API 26 to 32 plus quality tiers (section 10) |

## 3. Anatomy: the layer stack

A Liquid Glass element is drawn in one shader pass over a captured backdrop. These are the layers, in the order they are composited (bottom to top). Each has a token group; section 9 lists the defaults.

```
L9  grain            very light noise, breaks banding
L8  rim light        thin bright edge facing the light, faint opposite edge
L7  specular         soft highlight on the bevel, follows light direction
L6  inner shadow     darkening just inside the edge, facing away from light
L5  tint + vibrancy  HCT tint, saturation and luminance adjustment
L4  dispersion       slight RGB split in the lensed band
L3  lensing          refraction in the bevel band, optional center zoom
L2  blur             Gaussian blur of the backdrop
L1  backdrop         captured content behind the element
L0  outer shadow     drawn under the element, tinted by backdrop
```

### 3.1 Coordinates

All shader math is in pixels, with `p` the position relative to the element center. `size` is the element's half-size. `d = sdf(p)` is negative inside and 0 at the edge.

The bevel is the band `-bevelWidth <= d <= 0`. Inside it, define

```
t = clamp(-d / bevelWidth, 0, 1)      // 0 at the edge, 1 where the flat top starts
```

### 3.2 Height profile and normal

The glass is a slab with a rounded bevel. Height at the bevel follows a circular arc so the edge reads as a smooth curve:

```
h(t) = sqrt(1 - (1 - t)^2)            // 0 at edge, 1 on the flat top
```

The surface normal comes from the SDF gradient `g = normalize(grad(sdf))` and the slope of `h`:

```
slope = dh/dt = (1 - t) / max(sqrt(1 - (1 - t)^2), 1e-3)
N = normalize(vec3(g * slope * bevelCurvature, 1))
```

On the flat top `N = (0, 0, 1)` and nothing is lensed. The gradient can be computed analytically for each SDF shape or by central differences (2 extra SDF evaluations).

### 3.3 L2 blur

Gaussian blur of the backdrop with standard deviation `blurRadius`. The lens samples the blurred texture, so blur is applied first. Engines:

- AGSL: `RenderEffect.createBlurEffect` on the captured layer, then the shader reads it as a child.
- GL: dual-Kawase down/up sample chain, which matches a Gaussian closely at a fraction of the cost. Pass count is chosen from `blurRadius`.

### 3.4 L3 lensing

The physically based form uses Snell's law with a view ray straight into the screen:

```
I = vec3(0, 0, -1)
R = refract(I, N, 1.0 / ior)
offset = R.xy / max(-R.z, 1e-3) * thickness
```

The artist form is cheaper and easier to tune, and is the default:

```
offset = -g * refraction * pow(1 - t, edgeFalloff) * bevelWidth
```

Optional center magnification (Clear variant, slider thumb):

```
pCenter = p / centerZoom              // centerZoom >= 1
```

The final sample point is `uv = (center + pCenter + offset) / backdropSize`, clamped to the captured area. The capture is padded by `bevelWidth * refraction` on each side so the lens never reads outside it.

### 3.5 L4 dispersion

Red and blue are sampled with slightly different offsets:

```
r = sample(uv + offset * dispersion).r
g = sample(uv).g
b = sample(uv - offset * dispersion).b
```

Only active in the bevel band, because `offset` is zero on the flat top. Disabled on the Medium quality tier and below.

### 3.6 L5 tint and vibrancy

```
c = mix(c, tintColor.rgb, tintAlpha)
c = saturate(c, vibrancy)             // 1.0 = no change
c = c * luminanceGain + luminanceLift
```

`tintColor` comes from HCT (section 7). `tintAlpha`, `luminanceGain` and `luminanceLift` are driven by the adaptivity loop (section 6.1).

### 3.7 L6 inner shadow

```
innerShadow = innerShadowStrength * smoothstep(innerShadowWidth, 0, -d) * max(0, -dot(g, lightDir2))
c *= 1 - innerShadow
```

### 3.8 L7 specular and L8 rim light

Light direction `L` is a 3D unit vector. `lightDir2 = normalize(L.xy)`.

```
H = normalize(L + vec3(0, 0, 1))
spec = specularStrength * pow(max(dot(N, H), 0), specularShininess)

edge = smoothstep(rimWidth, 0, -d)
facing = dot(g, lightDir2)
rim = edge * (rimStrength * max(facing, 0) + rimBackStrength * max(-facing, 0))

fresnel = F0 + (1 - F0) * pow(1 - N.z, 5)
c = c + (spec + rim) * fresnel * specularColor
```

### 3.9 L9 grain

Static hash noise, not animated (animated grain shimmers at 120 Hz):

```
c += (hash(p) - 0.5) * grainAmount
```

### 3.10 L0 outer shadow

Drawn as a separate blurred SDF under the element.

```
radius  = shadowRadius * (1 + lensingShadowBoost * refraction)
color   = mix(shadowColor, backdropAverage, shadowBleed)
alpha   = shadowAlpha * adaptShadow     // adaptShadow from section 6.1
offsetY = shadowOffsetY
```

### 3.11 Edge anti-aliasing

Coverage is `clamp(0.5 - d / fwidth(d), 0, 1)`. Where `fwidth` isn't available, use `0.5 - d` with `d` in pixels.

## 4. Shape model

Every shape is a signed distance function, so lensing, rim, merging and morphing all use the same math.

| Shape | SDF |
|---|---|
| Rounded rect | `q = abs(p) - size + r; length(max(q, 0)) + min(max(q.x, q.y), 0) - r` |
| Capsule | rounded rect with `r = min(size.x, size.y)` |
| Circle | `length(p) - r` |
| M3E expressive shapes | polygon SDF built from `RoundedPolygon` vertices, cached per shape |

Corner radii follow the M3E shape scale (`ShapeDefaults` extra-small to extra-large and full). Nested glass corners are concentric: `innerRadius = outerRadius - padding`, never below 0.

Morphing between two shapes interpolates their SDFs: `d = mix(dA, dB, progress)`. Merging two elements uses a polynomial smooth minimum:

```
smin(a, b, k):
  h = max(k - abs(a - b), 0) / k
  return min(a, b) - h * h * k * 0.25
```

`k = mergeDistance`. Elements further apart than `k` stay separate. A merge group is drawn in one pass so the joined shape lenses as one piece of glass.

## 5. Variants and tiers

Two variants, as in the reference:

| | Regular | Clear |
|---|---|---|
| Use | Default; anything with text | Media controls over photos or video |
| Blur | full `blurRadius` | `blurRadius * 0.25` |
| Tint | adaptive | low, plus a dimming scrim behind content |
| Center zoom | off | optional |

Clear is allowed only when the content behind it is visually rich (photo, video, map) and the glyphs on it are bold. Otherwise use Regular.

Two tiers, which are GlassCON's own addition:

| | Control | Surface |
|---|---|---|
| Components | Button, IconButton, FAB, Switch, Slider, Chip, nav indicator | Card, Bottom sheet, Dialog, Top app bar, Navigation bar container |
| Lensing | full | 30 % of Control |
| Dispersion | on | off |
| Specular | on, follows touch | static, 50 % |
| Interaction | press, drag stretch, merge | none beyond M3 state layers |

Surface glass keeps large areas calm and readable; all of the liquid behaviour is on Control glass.

## 6. Behaviour

### 6.1 Adaptivity

Every frame (or every second frame on the Low tier), the engine reads the average luminance `Lb` of the backdrop under the element from a 4x4 downsample.

1. Smooth it: `Ls = Ls + (Lb - Ls) * (1 - exp(-dt / adaptTimeConstant))`.
2. Choose the glyph mode with hysteresis, so it doesn't flicker: switch to dark glyphs when `Ls > 0.55`, back to light glyphs when `Ls < 0.40`.
3. Raise `tintAlpha` and lower `luminanceGain` as content gets busier (higher local contrast in the 4x4 sample), up to the contrast target (section 11).
4. Raise `adaptShadow` from 1.0 to `maxAdaptShadow` as `Ls` approaches the glass's own luminance, so the element stays separated from the content.

Glyph mode is exposed to content as `LocalContentColor`, so icons and text inside the glass flip together.

### 6.2 Materialize

Appear and disappear animate `refraction`, `blurRadius` and `specularStrength` from 0 to their targets with the M3E default spatial spring. Opacity reaches 1 within the first 20 % of the animation. Nothing is ever drawn as half-transparent glass.

### 6.3 Press

On press down:

- Scale to `pressScale` with the fast spatial spring.
- Add a radial glow at the touch point: radius `pressGlowRadius`, strength `pressGlow`.
- Raise `tintAlpha` by `pressTintBoost`.
- Move the specular light toward the touch point (Control tier).

On release, all of these spring back. M3 state layers are still drawn on top for ripple and focus, at reduced alpha.

### 6.4 Drag stretch

While a Control is dragged (slider thumb, switch thumb, nav indicator), its shape stretches along the drag direction in proportion to velocity:

```
stretch = clamp(|v| / stretchVelocityRef, 0, 1) * maxStretch
size.along  *= 1 + stretch
size.across *= 1 - stretch * 0.5
```

It springs back to its rest shape when the drag stops.

### 6.5 Merge and split

Components that declare a merge group (segmented buttons, FAB menu, chip rows, nav indicator moving between items) are drawn as one SDF union with `smin`. When two members move apart past `mergeDistance` they separate with the spatial spring.

### 6.6 Scroll

Glass over a scrolling list re-captures its backdrop every frame. Top app bars and nav bars add a scroll-edge fade under them so content doesn't collide with their glyphs. The navigation bar may shrink to its compact form on scroll down and grow back on scroll up.

### 6.7 Light direction

Default light is fixed at the top left: `L = normalize(vec3(-0.4, -0.7, 0.6))` in screen space. With tilt enabled (`useDeviceTilt`), the rotation-vector sensor rotates `L` by up to `maxTiltDegrees`, low-pass filtered. Tilt is off by default and also off when reduce motion is on.

## 7. Color (HCT)

Tints come from the active M3 `ColorScheme`, which is generated by HCT dynamic color.

| Token | Light scheme | Dark scheme |
|---|---|---|
| `tintColor` (Regular) | `surface` | `surface` |
| `tintColor` (selected / pressed Control) | `primaryContainer` | `primaryContainer` |
| `tintColor` (Clear) | `scrim` | `scrim` |
| `specularColor` | white | `onSurface` at 90 % |
| `shadowColor` | `shadow` | `shadow` |
| glyphs, light mode | `onSurface` | `onSurface` |
| glyphs, dark mode | `inverseOnSurface` | `inverseOnSurface` |

Brand colors work through `GlassConTheme(colorScheme = ...)` the same way as with `MaterialTheme`.

## 8. Motion

All motion uses M3E's expressive motion scheme. GlassCON doesn't define its own spring values; it maps glass properties onto the scheme's spec types:

| Glass property | M3E spec |
|---|---|
| press scale, drag stretch, merge/split, nav indicator move | fast spatial |
| materialize, morph between shapes, bar shrink/grow | default spatial |
| tint, glow, specular movement, shadow strength | default effects |
| adaptivity (luminance) | not a spring; exponential smoothing, section 6.1 |

Spatial specs may overshoot (that is the bounce). Effects specs must not, since overshoot on tint or alpha reads as flicker.

Haptics: `CLOCK_TICK` on press, `SEGMENT_TICK` on merge/split and slider steps (with older-API equivalents), off when the system has haptic feedback off.

## 9. Tokens

All tokens live in `LiquidGlassTokens` and can be overridden through `GlassConTheme`. Distances are in dp and converted to px before they reach the shader.

### 9.1 Optics

| Token | Default (start) | Range | Layer |
|---|---|---|---|
| `blurRadius` | 12 dp | 0 to 40 | L2 |
| `bevelWidth` | 14 dp | 4 to 32 | L3 |
| `bevelCurvature` | 1.0 | 0.2 to 2 | L3 |
| `refraction` | 0.55 | 0 to 1.5 | L3 |
| `edgeFalloff` | 2.2 | 1 to 4 | L3 |
| `ior` (physical mode) | 1.5 | 1.0 to 2.0 | L3 |
| `thickness` (physical mode) | 18 dp | 4 to 48 | L3 |
| `centerZoom` | 1.0 | 1.0 to 1.4 | L3 |
| `dispersion` | 0.08 | 0 to 0.3 | L4 |
| `tintAlpha` | 0.12 | 0 to 0.6 | L5 |
| `vibrancy` | 1.25 | 1 to 1.8 | L5 |
| `luminanceGain` | 1.0 | 0.7 to 1.2 | L5 |
| `luminanceLift` | 0.03 | -0.1 to 0.15 | L5 |
| `innerShadowStrength` | 0.10 | 0 to 0.4 | L6 |
| `innerShadowWidth` | 6 dp | 0 to 16 | L6 |
| `specularStrength` | 0.35 | 0 to 1 | L7 |
| `specularShininess` | 48 | 4 to 256 | L7 |
| `F0` | 0.04 | 0.02 to 0.1 | L7/L8 |
| `rimWidth` | 1.5 dp | 0.5 to 4 | L8 |
| `rimStrength` | 0.9 | 0 to 1.5 | L8 |
| `rimBackStrength` | 0.25 | 0 to 1 | L8 |
| `grainAmount` | 0.012 | 0 to 0.05 | L9 |

### 9.2 Shadow

| Token | Default (start) | Range |
|---|---|---|
| `shadowRadius` | 16 dp | 0 to 48 |
| `shadowOffsetY` | 4 dp | 0 to 16 |
| `shadowAlpha` | 0.18 | 0 to 0.5 |
| `shadowBleed` | 0.35 | 0 to 1 |
| `lensingShadowBoost` | 0.5 | 0 to 1.5 |
| `maxAdaptShadow` | 1.8 | 1 to 3 |

### 9.3 Behaviour

| Token | Default (start) | Range |
|---|---|---|
| `adaptTimeConstant` | 150 ms | 50 to 500 |
| `pressScale` | 1.04 | 1.0 to 1.12 |
| `pressGlow` | 0.25 | 0 to 0.6 |
| `pressGlowRadius` | 48 dp | 16 to 120 |
| `pressTintBoost` | 0.08 | 0 to 0.3 |
| `maxStretch` | 0.18 | 0 to 0.4 |
| `stretchVelocityRef` | 2000 dp/s | 500 to 5000 |
| `mergeDistance` | 16 dp | 0 to 48 |
| `useDeviceTilt` | false | bool |
| `maxTiltDegrees` | 20 | 0 to 45 |

Surface tier multiplies `refraction` by 0.3, sets `dispersion` to 0 and `specularStrength` to half.

## 10. Rendering contract

### 10.1 Pipeline

1. Capture: the content behind the glass is recorded into a Compose `GraphicsLayer`. The glass element itself is excluded from the capture (no glass-on-glass feedback). The capture area is the element bounds plus padding for blur and lens.
2. Blur: engine-specific (section 3.3).
3. Shade: one fragment pass running layers L3 to L9 with the uniforms below.
4. Shadow: one pass for L0, drawn under the element.
5. Content: the component's own content (icons, text) is drawn on top, with glyph color from adaptivity.

### 10.2 Shared uniforms

Both engines take exactly the same uniform set. A test fails if the two shader sources declare different uniforms.

```
float2 uResolution, uCenter, uHalfSize
float4 uCornerRadii          // tl, tr, br, bl
float  uBevelWidth, uBevelCurvature, uRefraction, uEdgeFalloff, uCenterZoom
float  uDispersion
float4 uTint                 // rgb + tintAlpha
float  uVibrancy, uLumGain, uLumLift
float  uInnerShadowStrength, uInnerShadowWidth
float3 uLightDir
float  uSpecStrength, uSpecShininess, uF0
float  uRimWidth, uRimStrength, uRimBackStrength
float3 uSpecColor
float  uGrain
float2 uPressPoint
float  uPressGlow, uPressGlowRadius
float  uMaterialize          // 0..1
```

The AGSL and GLSL sources are generated from one template at build time (Phase 3), so the math can't drift between engines.

### 10.3 Quality tiers

| Tier | Chosen when | What is on |
|---|---|---|
| High | AGSL engine, or GL with a fast GPU | everything |
| Medium | mid-range GPU, or frame time over budget | no dispersion, blur at half resolution, adaptivity every frame |
| Low | old GPU, or still over budget | blur, tint, rim, shadow; no lensing; adaptivity every 2nd frame |
| Fallback | no engine, battery saver, reduce transparency | solid M3 tonal surface with the same shape, shadow and motion |

The engine measures frame time at runtime and steps down one tier after 30 frames over budget. It never steps up during a session.

### 10.4 Budget

At 120 Hz the frame is 8.3 ms. All glass on screen together gets at most 2.5 ms of GPU time on the High tier. As a starting rule, at most 6 Control-tier elements lens at once; any further ones render at Medium.

## 11. Accessibility

- Contrast: glyphs on glass must reach 4.5:1 (3:1 for large text and icons) against the composited glass color. Adaptivity raises `tintAlpha` until the estimate meets the target. If `tintAlpha` hits its max and contrast is still short, the element switches to Fallback.
- Reduce transparency (or high-contrast text): Fallback tier.
- Reduce motion (animator duration scale 0, or the remove-animations setting): springs become snaps, no drag stretch, no tilt, no merge animation (members still join).
- Battery saver: Fallback tier.
- Font scale: glass shapes grow with content; bevel width stays in dp.
- Touch targets: 48 dp minimum, the visual glass may be smaller.
- TalkBack: components keep their M3 semantics; glass is decoration only.

## 12. Usage rules

1. Glass is for controls and navigation floating above content. Content (list items, images, body text) is not glass.
2. No glass on glass. When a glass element would sit on another, the upper one uses Fallback or a plain M3 state layer.
3. Clear variant only over rich media with bold glyphs (section 5).
4. Use Control tier for things you touch and Surface tier for containers.
5. Don't override `refraction` above 1.0 on Surface tier; large areas of strong lensing make text behind them unreadable.
6. Keep nested corners concentric (section 4).

## 13. Open questions for Phase 2

1. Fastest backdrop upload path on API 26 to 27 (no `HardwareBuffer` from `Image`), measured on real devices.
2. Whether the GL engine renders through a `TextureView` per element or one shared surface per window.
3. Exact cost of per-frame 4x4 luminance readback on the GL path, and whether to read it one frame late to avoid a pipeline stall.
4. Whether `RenderEffect` blur followed by a `RuntimeShader` child on API 33+ handles 6 elements within budget, or blur needs to be shared per window.

## 14. References

- Apple, WWDC25 session 219 "Meet Liquid Glass": https://developer.apple.com/videos/play/wwdc2025/219/
- Apple Human Interface Guidelines, Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- Apple, Liquid Glass technology overview: https://developer.apple.com/documentation/technologyoverviews/liquid-glass
- Apple Newsroom, June 2025 design announcement: https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/
- Material 3 Expressive motion: `androidx.compose.material3.MotionScheme`
- Inigo Quilez, 2D distance functions and smooth minimum: https://iquilezles.org/articles/distfunctions2d/ and https://iquilezles.org/articles/smin/
