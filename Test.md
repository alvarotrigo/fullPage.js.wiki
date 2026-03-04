![slider-effects](https://github.com/user-attachments/assets/f7b1d6e0-a261-4d7e-bf64-940b281ac08b)

Read the [use of fullPage.js Extensions](https://alvarotrigo.com/fullPage/docs/#use-extensions) before using the `effects` option.

- [Live demo](http://alvarotrigo.com/fullPage/extensions/slider-effects.html)
- [20+ Available Presets](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#20-available-presets)
- [Effect Options Parameters](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#effects-options-parameters)
  - [Option Parameters Overview](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#options-parameters-overview)
- [Disable on Mobile](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#disable-on-mobile)
- [Methods](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#methods)
- [Incompatibilities](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-%22Effects%22#incompatibilities)

# Effects Options Documentation

| Option  | Description |
| ------------- | ------------- |
| **effects**  <br><sub>type:[Boolean/String]</sub>| (default `false`). Enables or configures the effects extension. Possible values are `false`, `true`, or a preset name as string to use predefined effect settings. |
| **effectsOptions:**  <br><sub>type: Object</sub>| (default: `{}`). Allows to configure the parameters for the effects when using `effects:true`. Available options detailed below. |

## 20+ Available Presets

Instead of configuring all options manually, you can use one of these predefined presets by passing its name as a string to the `effects` option. Click on each preset to see its detailed configuration:

<details>
<summary><strong>stack</strong> - Stacks sections on top of each other</summary>

```javascript
{
    scale: {
        past: 1,
        future: 1
    },
    useShadow: true,
    offset: {
        past: -100,
        future: 0
    },
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>stackCover</strong> - Sections cover the previous ones while stacking</summary>

```javascript
{
    scale: {
        past: 1,
        future: 1
    },
    useShadow: true,
    offset: {
        past: 0,
        future: 100
    },
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>scale</strong> - Scales sections while moving</summary>

```javascript
{
    scale: {
        past: 0.85,
        future: 1
    },
    useShadow: true,
    offset: {
        past: -100,
        future: 0
    },
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>scaleFade</strong> - Combines scaling with fade effect</summary>

```javascript
{
    scale: {
        past: 0.8,
        future: 1
    },
    useShadow: false,
    offset: {
        past: -80,
        future: 0
    },
    opacity: {
        past: 0,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>cover</strong> - Sections slide over previous ones</summary>

```javascript
{
    scale: {
        past: 0.8,
        future: 1
    },
    useShadow: true,
    offset: {
        past: 0,
        future: 100
    },
    opacity: {
        past: 0,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>coverZoom</strong> - Cover effect with zoom animation</summary>

```javascript
{
    scale: {
        past: 0.5,
        future: 1
    },
    useShadow: true,
    skew: 0,
    offset: {
        past: 0,
        future: 100
    },
    delay: {
        past: 0,
        future: 400
    },
    easing: {
        past: 'cubic-bezier(0.645, 0.045, 0.355, 1.000)'
    },
    visibility: {
        past: 'hidden'
    },
    zIndex: 'natural',
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'
}
```
</details>

<details>
<summary><strong>door</strong> - 3D door opening effect</summary>

```javascript
{
    perspective: 500,
    scale: {
        past: 1,
        future: 1
    },
    easing: {
        past: 'cubic-bezier(0.645, 0.045, 0.355, 1.000)'
    },
    useShadow: false,
    offset: {
        past: 0,
        future: 100
    },
    rotate: {
        past: '1, 0, 0, -10deg',
        future: '1, 0, 0, 3deg'
    },
    transformOrigin: {
        past: '50% 0%',
        future: '50% 0%'
    },
    opacity: {
        past: 0.2,
        future: 1
    },
    delay: {
        past: 0,
        future: 300
    },
    visibility: {
        past: 'hidden'
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>carousel3d</strong> - 3D carousel rotation</summary>

```javascript
{
    perspective: 1000,
    scale: {
        past: 0.8,
        future: 0.8
    },
    useShadow: false,
    offset: {
        past: -100,
        future: 100
    },
    rotate: {
        past: '1, 0, 0, -30deg',
        future: '1, 0, 0, 30deg'
    },
    transformOrigin: {
        past: '50% 50%',
        future: '50% 50%'
    },
    opacity: {
        past: 0,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>cube</strong> - 3D cube rotation</summary>

```javascript
{
    perspective: 300,
    scale: {
        past: 1,
        future: 1
    },
    useShadow: false,
    offset: {
        past: -100,
        future: 100
    },
    rotate: {
        past: '1, 0, 0, 30deg',
        future: '1, 0, 0, -30deg'
    },
    transformOrigin: {
        past: '50% 100%',
        future: '50% 0%'
    },
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>vortex</strong> - Rotating vortex effect</summary>

```javascript
{
    scale: {
        past: 1.3,
        future: 0.7
    },
    rotate: {
        past: '0, 0, 1, -3deg',
        future: '0, 0, 1, 3deg'
    },
    useShadow: false,
    offset: {
        past: 0,
        future: 0
    },
    opacity: {
        past: 0,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>focus</strong> - Focus/unfocus effect while scrolling</summary>

```javascript
{
    scale: {
        past: 0.8,
        future: 0.8
    },
    useShadow: false,
    offset: {
        past: -100,
        future: 100
    },
    opacity: {
        past: 0,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>inertia</strong> - Smooth inertia-based sliding effect</summary>

```javascript
{
    useShadow: false,
    skew: 5,
    offset: {
        past: -100,
        future: 100
    },
    delay: {
        past: 0,
        future: 100
    }
}
```
</details>

<details>
<summary><strong>coverInverted</strong> - Cover effect with inverted direction</summary>

```javascript
{
    scale: {
        past: 0.8,
        future: 1
    },
    useShadow: true,
    offset: {
        past: 0,
        future: -100
    },
    opacity: {
        past: 0,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>coverZoomInverted</strong> - Cover zoom effect with inverted direction</summary>

```javascript
{
    scale: {
        past: 0.5,
        future: 1
    },
    useShadow: true,
    skew: 0,
    offset: {
        past: 0,
        future: -100
    },
    delay: {
        past: 0,
        future: 400
    },
    easing: {
        past: 'cubic-bezier(0.645, 0.045, 0.355, 1.000)'
    },
    visibility: {
        past: 'hidden'
    },
    zIndex: 'natural',
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'
}
```
</details>

<details>
<summary><strong>zoomStack</strong> - Stack effect with zoom animation</summary>

```javascript
{
    scale: {
        past: 1,
        future: 2
    },
    useShadow: false,
    skew: 0,
    offset: {
        past: -100,
        future: 100
    },
    delay: {
        past: 0,
        future: 0
    },
    visibility: {
        past: 'hidden'
    },
    zIndex: 'inverted',
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'
}
```
</details>

<details>
<summary><strong>zoom</strong> - Simple zoom effect</summary>

```javascript
{
    scale: {
        past: 1.3,
        future: 1.3
    },
    useShadow: false,
    offset: {
        past: 0,
        future: 0
    },
    opacity: {
        past: 0,
        future: 0
    },
    easing: {
        past: 'cubic-bezier(0.645, 0.045, 0.355, 1.000)',
        future: 'cubic-bezier(0.645, 0.045, 0.355, 1.000)'
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'inverted'
}
```
</details>

<details>
<summary><strong>stackFade</strong> - Stack effect with fade animation</summary>

```javascript
{
    scale: {
        past: 1,
        future: 1
    },
    useShadow: false,
    skew: 0,
    offset: {
        past: -100,
        future: 20
    },
    delay: {
        past: 0,
        future: 100
    },
    visibility: {
        past: 'hidden'
    },
    zIndex: 'inverted',
    opacity: {
        past: 1,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'
}
```
</details>

<details>
<summary><strong>elastic</strong> - Elastic stretching effect</summary>

```javascript
{
    scale: {
        past: '1, 4',
        future: '1, 4'
    },
    useShadow: false,
    skew: 0,
    offset: {
        past: -100,
        future: 100
    },
    delay: {
        past: 0,
        future: 100
    },
    transformOrigin: {
        past: '50% 100%',
        future: '50% 0%'
    },
    visibility: {
        past: 'hidden'
    },
    zIndex: 'inverted',
    opacity: {
        past: 1,
        future: 1
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'
}
```
</details>

<details>
<summary><strong>innerCube</strong> - Inner cube rotation effect</summary>

```javascript
{
    useShadow: false,
    offset: {
        past: -100,
        future: 100
    },
    opacity: {
        past: 0.3,
        future: 0.3
    },
    perspective: 1000,
    transformOrigin: {
        past: '50% 100%',
        future: '50% 0%'
    },
    rotate: {
        past: '1, 0, 0, -90deg',
        future: '1, 0, 0, 90deg'
    },
    delay: {
        past: 0,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>push</strong> - Push effect with 3D rotation</summary>

```javascript
{
    useShadow: false,
    offset: {
        past: 0,
        future: 100
    },
    opacity: {
        past: 0,
        future: 0
    },
    perspective: 1000,
    transformOrigin: {
        past: '50% 0%',
        future: '50% 100%'
    },
    rotate: {
        past: '1, 0, 0, -90deg',
        future: '0, 0, 0, 0'
    },
    delay: {
        past: 0,
        future: 100
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>zoomOut</strong> - Zoom out effect</summary>

```javascript
{
    scale: {
        past: 0.8,
        future: 0.8
    },
    useShadow: false,
    offset: {
        past: 0,
        future: 0
    },
    opacity: {
        past: 1,
        future: 0
    },
    delay: {
        past: 0,
        future: 700
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

<details>
<summary><strong>fadeStack</strong> - Fade effect with stacking</summary>

```javascript
fadeStack: {
    scale: {
        past: 1,
        future: 0.8
    },
    useShadow: false,
    offset:  {
        past: 0,
        future: 0
    },
    opacity: {
        past: 1,
        future: 0
    },
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)',
    zIndex: 'natural'
}
```
</details>

Example usage:
```javascript
new fullpage('#fullpage', {
    effects: 'coverZoom'  // Using a preset
});

// Or with custom options:
new fullpage('#fullpage', {
    effects: true,
    effectsOptions: {
        scale: { past: 0.7, future: 1 },
        offset: { past: -100, future: 100 },
        opacity: { past: 0.2, future: 1 }
    }
});
```

## Effects Options Parameters

| Option  | Description |
| ------------- | ------------- |
| **scale**  | (default: `1`). Controls the scaling factor for sections. `past` affects sections that have moved up, `future` affects sections that will move up. Values are numbers where 1 represents normal size. |
| **offset**  | (default: `0`). Defines the Y-axis offset in pixels for sections. `past` determines how far up previous sections move, `future` determines how far down upcoming sections start. |
| **opacity**  | (default: `1`). Sets the opacity level for sections. `past` controls visibility of sections that moved up, `future` controls sections that will move up. Values range from 0 to 1. |
| **delay**  | (default: `0`). Specifies animation delay in milliseconds for sections. `past` sets delay for sections moving up, `future` sets delay for upcoming sections. |
| **visibility**  | (default: `visible`). Determines if past sections remain visible after moving out of view. Currently only supports `past` property with 'hidden' value. |
| **rotate**  | (default: `0, 0, 0, 0`). Defines 3D rotation for sections using rotate3d transform. Format is 'x, y, z, angle'. `past` rotates previous sections, `future` rotates upcoming sections. |
| **transformOrigin**  | (default: `50% 100%` for past, `50% 0%` for future). Sets the origin point for transformations. |
| **perspective**  | (default: `1000`). Defines the perspective depth for 3D transforms in pixels. Higher values create less dramatic 3D effects. |
| **zIndex**  | (default: `natural`). Determines z-index stacking order. Can be "natural" (lower sections have lower z-index) or "inverted" (lower sections have higher z-index). |
| **skew**  | (default: `0`). Applies a skew transformation to sections in degrees. A value of 0 means no skew. |
| **useShadow**  | (default: `false`). Boolean flag to enable/disable drop shadow effect on sections during movement. |
| **shadow**  | (default: CSS shadow value). Customizes the CSS shadow property for sections. |


### Options Parameters Overview
Here's a complete example object showing all possible effect parameters:

```javascript
const effectsOptions = {
    scale: {
        past: 0.8,     // Scale for sections that moved up
        future: 1      // Scale for sections that will move up
    },
    offset: {
        past: -100,    // Y-axis offset in pixels for sections that moved up
        future: 100    // Y-axis offset for sections that will move up
    },
    opacity: {
        past: 0.5,     // Opacity for sections that moved up (0-1)
        future: 1      // Opacity for sections that will move up (0-1)
    },
    delay: {
        past: 200,     // Animation delay in ms for sections moving up
        future: 300    // Animation delay for upcoming sections
    },
    visibility: {
        past: 'hidden' // Visibility of past sections ('visible' or 'hidden')
    },
    rotate: {
        past: '1, 0, 0, -30deg',    // 3D rotation for past sections (x, y, z, angle)
        future: '1, 0, 0, 30deg'    // 3D rotation for future sections
    },
    transformOrigin: {
        past: '50% 100%',    // Transform origin point for past sections
        future: '50% 0%'     // Transform origin point for future sections
    },
    perspective: 1000,       // 3D transform perspective depth in pixels
    zIndex: 'natural',       // Section stacking order ('natural' or 'inverted')
    skew: 0,                // Skew transformation in degrees
    useShadow: true,        // Enable/disable shadow effect
    shadow: '0 22px 100px 0 rgba(0, 0, 0, 0.7)'  // Custom shadow CSS value
};
```

## Disable on mobile
You can disable the effect based on the screen dimensions in the same way that you can disable fullPage.js snap effect. 
Use the [responsive options available in fullPage.js](https://alvarotrigo.com/fullPage/docs/#responsivewidth): `responsiveWidth` or `responsiveHeight`, where you define a threshold in pixels.

```js
new fullpage('#fullpage', {
    effects: 'focus',

    // disabling fullpage and slider effects under 1000px width
    responsiveWidth: 1000
}
```

## Methods
You can see them in action [in the demo page](http://alvarotrigo.com/fullPage/extensions/slider-effects.html)

### setOption(optionName, value)
Sets a value for a given option. `optionName` can be any of of the options available in `effectsOptions`. (`color`, `speed` or `zIndex`).

```js
// setting a new value for the delay.past option
fullpage_api.effects.setOption('options', {delay: {past: 200}});


// setting a new effect using a preset name
fullpage_api.effects.setOption('preset', 'vortex');
```
---


### turnOn()
Enables the drop effect. Useful if you need to enable it dynamically at a certain point in time.

```js
fullpage_api.effects.turnOn();
```
---
### turnOff()
Turns off the drop effect.
```javascript

fullpage_api.effects.turnOff();
```

## Incompatibilities

- [Drag And Move extension](https://alvarotrigo.com/fullPage/extensions/drag-and-move.html)
- [Parallax Backgrounds extension](https://alvarotrigo.com/fullPage/extensions/parallax.html)
- [Offest Sections extension](https://alvarotrigo.com/fullPage/extensions/offset-sections.html)
- `scrollBar:true` option
- `autoScrolling: false` option
- `css3: false` option