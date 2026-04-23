![cinematic-effects](https://github.com/user-attachments/assets/20d6a57f-1b03-4b54-be76-bdae41c503b6)

Read the [use of fullPage.js Extensions](https://alvarotrigo.com/fullPage/docs/#use-extensions) before using the `cinematic` option.

- [Live demo](http://alvarotrigo.com/fullPage/extensions/cinematic.html)
- [Loading Extension Files](#loading-extension-files)
- [React & Vue wrappers](#react--vue-wrappers)
- [Options](#options)
- [Available Effects](#available-effects)
- [Methods](#methods)
- [Incompatibilities](#incompatibilities)
- [External Images and CORS](#external-images-and-cors)

## Loading Extension Files

The extension provides two ways to load the cinematic effects:

### Option 1: All-in-one file (simplest)
Include the single bundled file that contains the core engine and all 61+ effects:

```html
<script src="dist/fullpage.cinematic.min.js"></script>
```

### Option 2: Core + individual effects (lighter)
If you only need one or a few effects, you can include the core file and only the specific effect(s) you need. This results in a smaller total file size.

1. Include the core file (required):
```html
<script src="dist/fullpage.cinematic.core.min.js"></script>
```

2. Include only the effect(s) you need:
```html
<script src="dist/effects/zoom.js"></script>
```

You can include multiple effects if needed:
```html
<script src="dist/fullpage.cinematic.core.min.js"></script>
<script src="dist/effects/zoom.js"></script>
<script src="dist/effects/ripple.js"></script>
<script src="dist/effects/glitch.js"></script>
```

This way you only load the code for the effects you actually use.

## React & Vue wrappers

### React / react-fullpage

The cinematic extension is fully compatible with [react-fullpage](https://github.com/alvarotrigo/react-fullpage). Load the files via the `pluginWrapper` prop and pass `cinematic`, `cinematicOptions`, and `cinematicKey` as regular props, the same as any other fullPage.js option.

```jsx
const pluginWrapper = () => {
  require('./path/to/fullpage.cinematic.min');

  // Or, when using core + individual effects (order matters: core must come first):
  // require('./path/to/fullpage.cinematic.core.min');
  // require('./path/to/effects/zoom');
};

<ReactFullpage
  pluginWrapper={pluginWrapper}
  licenseKey={'YOUR_LICENSE_KEY'}
  cinematicKey={'YOUR_CINEMATIC_KEY'}
  cinematic={'zoom'}
  scrollingSpeed={1000}
  render={...}
/>
```

### Vue / vue-fullpage.js

The cinematic extension is fully compatible with [vue-fullpage.js](https://github.com/alvarotrigo/vue-fullpage.js) and is loaded the same way as any other fullPage.js extension: import the file(s) before importing `VueFullPage`, and pass options via the `options` object.

When using core + individual effects, import the core file first — effects register themselves on the core, so order matters.

## Options

### cinematic

| Option  | Description |
| ------------- | ------------- |
| **cinematic**  <br><sub>type: [Boolean/String]</sub>| (default `false`). Enables or configures the cinematic extension. Possible values are `false`, `true` (uses the default `zoom` effect), or an effect name as string to use a specific effect. See [Available Effects](#available-effects) for the full list. |

```javascript
new fullpage('#fullpage', {
    cinematic: 'zoom'
});
```

### cinematicOptions

| Option  | Description |
| ------------- | ------------- |
| **cinematicOptions**  <br><sub>type: Object</sub>| (default: `{}`). Configures the parameters for cinematic transitions. Available sub-options: |

| Parameter | Description |
| ------------- | ------------- |
| **animateContent**  <br><sub>type: Boolean</sub>| (default: `true`). When set to `true`, the HTML content within sections will animate during the transition, complementing the background shader effect. |
| **contentDistance**  <br><sub>type: Number</sub>| (default: `50`). The distance in pixels that content travels when animating in/out. Only applies when `animateContent: true`. |
| **contentEasing**  <br><sub>type: String</sub>| (default: `'ease-out'`). The CSS easing function for content animations. Accepted values: `'ease-out'`, `'ease-in'`, `'ease'`, `'ease-in-out'`, `'linear'`. Only applies when `animateContent: true`. |
| **contentDirection**  <br><sub>type: String</sub>| (default: `'auto'`). The direction of content animation. Accepted values: `'auto'` (follows scroll direction), `'vertical'` (always animates up/down), `'horizontal'` (always animates left/right), `'none'` (fade only, no movement). Only applies when `animateContent: true`. |
| **backgroundSelector**  <br><sub>type: String</sub>| (default: `null`). CSS selector of the element whose background should be used for the effect. Defaults to your `sectionSelector` — set this when the background lives on a child element (e.g. `.fp-bg`) instead of the section itself. |

The transition speed is controlled by fullPage.js's `scrollingSpeed` option (default: `700`ms).

Complete example with all options:

```javascript
new fullpage('#fullpage', {
    cinematic: 'zoom',              // Any of the 61+ available effect names
    scrollingSpeed: 1000,           // Controls transition duration
    cinematicOptions: {
        animateContent: true,       // Animate content during transitions
        contentDistance: 50,        // Pixels content travels when animating in/out
        contentEasing: 'ease-out',  // CSS easing for content animations
        contentDirection: 'auto',   // 'auto', 'vertical', 'horizontal', 'none'
        backgroundSelector: null    // e.g. '.fp-bg' to read backgrounds from a child element
    }
});
```

### Using a custom background element

By default the background is read from the section/slide itself. If you paint the background on a child element (e.g. `.fp-bg`), point `backgroundSelector` at it:

```html
<div class="section">
    <div class="fp-bg" style="background-image: url('img/1.jpg');"></div>
    <div class="content">...</div>
</div>
```

```javascript
new fullpage('#fullpage', {
    cinematic: 'zoom',
    cinematicOptions: {
        backgroundSelector: '.fp-bg'
    }
});
```

When resolving the background element for a section, the extension checks the section itself first, then searches its descendants (ignoring matches that belong to nested slides). If the matched child has no readable background, the section/slide is used as a fallback.

### Disable on mobile

You can disable the effect based on the screen dimensions in the same way that you can disable fullPage.js snap effect.
Use the [responsive options available in fullPage.js](https://alvarotrigo.com/fullPage/docs/#responsivewidth): `responsiveWidth` or `responsiveHeight`, where you define a threshold in pixels.

```js
new fullpage('#fullpage', {
    cinematic: 'zoom',

    // disabling fullpage and cinematic effects under 1000px width
    responsiveWidth: 1000
});
```

## Available Effects

You can pass an effect name as a string to the `cinematic` option. All effects are WebGL shader-based transitions that run on the GPU for smooth 60fps animations.

### Basic Effects

- **`shockwave`** - Radial shockwave expanding from center
- **`zoom`** - Barrel distortion zoom effect (Default)
- **`ripple`** - Concentric ripple waves from center
- **`glitch`** - Digital glitch artifact effect
- **`vortex`** - Spinning vortex spiral distortion

### Classic Effects

- **`pixelate`** - Retro 8-bit pixelated blocks
- **`chromatic`** - Chromatic aberration with color separation
- **`squeeze`** - Elastic horizontal compression
- **`fold`** - 3D perspective fold rotation
- **`drain`** - Hypnotic spiral funnel effect
- **`heat`** - Organic heat shimmer distortion
- **`tunnel`** - Cylindrical tunnel portal effect
- **`stretch`** - Elastic rubber band stretching
- **`shatter`** - Voronoi-like shattering glass
- **`curtainHorizontal`** - Horizontal fabric curtain pull
- **`curtainVertical`** - Vertical fabric curtain pull

### Advanced Effects

- **`melt`** - Column-based dripping/melting effect
- **`wave`** - Directional horizontal wave sweep
- **`burn`** - Burn front with heat distortion and glow
- **`kaleidoscope`** - Rotationally symmetric mandala pattern
- **`displace`** - Perlin noise-based displacement
- **`wavePixel`** - Pixelated wave transition

### Geometric Effects

- **`dots`** - Circular dots grid transition
- **`dotsCircle`** - Circular arrangement of expanding dots
- **`flyeye`** - Fly-eye lens distortion
- **`morphX`** - Horizontal morph/warp
- **`morphY`** - Vertical morph/warp
- **`squares`** - Grid of squares transition
- **`circleOpen`** - Circle opening/closing transition
- **`pinwheel`** - Pinwheel rotation effect
- **`radial`** - Radial gradient reveal
- **`randomSquares`** - Random square grid tiles
- **`windowBlinds`** - Venetian blind effect
- **`skew`** - Skew transformation transition

### Polygon Effects

- **`polygonsFall`** - Falling polygon pieces
- **`polygonsMorph`** - Morphing polygon shapes
- **`polygonsWind`** - Wind-blown polygons

### Page Curl Effects

- **`pageCurlRight`** - Page curl from right side
- **`pageCurlLeft`** - Page curl from left side
- **`pageCurlTop`** - Page curl from top
- **`pageCurlBottom`** - Page curl from bottom

### 3D Effects

- **`cube`** - 3D cube rotation
- **`cubeX`** - 3D cube rotation on X-axis
- **`cubeY`** - 3D cube rotation on Y-axis
- **`doorway`** - Perspective doorway opening
- **`coverflow`** - Album coverflow-style 3D flip

### Special Effects

- **`blur`** - Gaussian blur fade
- **`presentation`** - Stereo/ViewMaster presentation flip
- **`interferences`** - CRT interference wave pattern
- **`heart`** - Heart-shaped reveal
- **`page`** - Book page flip effect
- **`perlinNoise`** - Perlin noise-based reveal
- **`glob`** - Organic blob-like transition
- **`waterDrop`** - Water droplet ripple effect
- **`swirl`** - Swirling vortex motion
- **`rotateScale`** - Rotate and scale transform
- **`peelX`** - Horizontal peeling strips
- **`peelY`** - Vertical peeling strips
- **`magicBall`** - Crystal ball distortion effect
- **`water`** - Underwater wave distortion
- **`glass`** - Frosted glass blur transition

### Summary Table

| Name | Feel | Best for |
|------|------|----------|
| `shockwave` | Punchy / energetic | Hero sections, product launches |
| `zoom` | Cinematic / immersive | Film, photography |
| `ripple` | Fluid / natural | Nature, water themes |
| `glitch` | Digital / cyberpunk | Tech, gaming, music |
| `vortex` | Dynamic / spinning | Art, experimental |
| `pixelate` | Retro / 8-bit | Gaming, tech brands |
| `chromatic` | Cinematic / lens glitch | Film, music, editorial |
| `squeeze` | Punchy / elastic | Portfolio, product |
| `fold` | Elegant / 3D perspective | Publishing, luxury |
| `drain` | Surreal / hypnotic | Art, experimental |
| `heat` | Dreamy / organic | Travel, nature |
| `tunnel` | Sci-fi / immersive | Tech, space, gaming |
| `stretch` | Playful / rubbery | Creative, fun brands |
| `shatter` | Dramatic / high-impact | Action, sports, bold |
| `curtainHorizontal` | Theatrical / stage-like | Events, theatre |
| `curtainVertical` | Theatrical / vertical | Events, presentations |
| `melt` | Surreal / liquid | Art, horror, dark |
| `wave` | Fluid / directional | Ocean, nature, calm |
| `burn` | Intense / organic wipe | Drama, action, reveal |
| `kaleidoscope` | Geometric / psychedelic | Music, festivals, art |
| `blur` | Soft / dreamy | Photography, fashion |
| `cube` | 3D / mechanical | Tech, architecture |
| `coverflow` | Sleek / album-style | Music, galleries |
| `pageCurlRight` | Editorial / bookish | Publishing, magazines |
| `doorway` | 3D / dramatic | Real estate, tours |
| `heart` | Fun / themed | Events, holidays |
| `presentation` | Retro / ViewMaster | Portfolios, showcases |
| `interferences` | Analog / CRT | Retro tech, vaporwave |
| `magicBall` | Mystical / distorted | Fantasy, creative |
| `skew` | Angular / dynamic | Modern, editorial |
| `water` | Fluid / submerged | Ocean, nature, spa |
| `glass` | Frosted / elegant | Luxury, minimalist |

## Methods
You can see them in action [in the demo page](http://alvarotrigo.com/fullPage/extensions/cinematic.html).

### setOption(optionName, value)
Sets a value for a given option. `optionName` can be `effect` or any of the options available in `cinematicOptions` (`animateContent`, `contentDistance`, `contentEasing`, or `contentDirection`).

To change the transition speed, use fullPage.js's own method: `fullpage_api.setScrollingSpeed(value)`.

To change the effect dynamically at runtime, use `setOption('effect', effectName)`.

```js
// changing the effect dynamically at runtime
fullpage_api.cinematic.setOption('effect', 'ripple');

// disabling content animation
fullpage_api.cinematic.setOption('animateContent', false);

// changing content animation options
fullpage_api.cinematic.setOption('contentDistance', 75);
fullpage_api.cinematic.setOption('contentEasing', 'ease-in-out');
fullpage_api.cinematic.setOption('contentDirection', 'vertical');
```
---

### turnOn()
Enables the cinematic effect. Useful if you need to enable it dynamically at a certain point in time.

```js
fullpage_api.cinematic.turnOn();
```
---
### destroy()
Deactivates and cleans up the cinematic effect, freeing WebGL resources.
```javascript
fullpage_api.cinematic.destroy();
```

## Incompatibilities

- [Drag And Move extension](https://alvarotrigo.com/fullPage/extensions/drag-and-move.html)
- [Parallax Backgrounds extension](https://alvarotrigo.com/fullPage/extensions/parallax.html)
- [Offset Sections extension](https://alvarotrigo.com/fullPage/extensions/offset-sections.html)
- [Effects extension](https://alvarotrigo.com/fullPage/extensions/slider-effects.html)
- `scrollBar:true` option
- `autoScrolling: false` option
- `css3: false` option

## External Images and CORS

Because the cinematic extension renders images as WebGL textures, the browser's [CORS policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) applies. Images loaded from a different domain than your page must be served with the `Access-Control-Allow-Origin` header, otherwise the browser will block them and the effect will not work.

**The safest option is to use images hosted on the same domain as your page** (e.g. your WordPress media library).

If you need to use images from an external domain, that server must send the appropriate CORS header:

```
Access-Control-Allow-Origin: *
```

### How to enable CORS headers on common setups

**nginx:**
```nginx
location ~* \.(jpg|jpeg|png|webp|gif)$ {
    add_header Access-Control-Allow-Origin *;
}
```

**Apache / .htaccess:**
```apache
<FilesMatch "\.(jpg|jpeg|png|webp|gif)$">
    Header set Access-Control-Allow-Origin "*"
</FilesMatch>
```

### Using a CDN

Many modern image CDNs send CORS headers by default and work out of the box:
- [Cloudinary](https://cloudinary.com)
- [Bunny.net](https://bunny.net)
- [Cloudflare Images](https://www.cloudflare.com/developer-platform/products/cloudflare-images/)
- [imgix](https://imgix.com)

### WordPress users

Upload your images to the WordPress **Media Library** — they will be served from your own domain and require no CORS configuration.
