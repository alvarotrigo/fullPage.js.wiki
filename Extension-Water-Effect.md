![water-effect-fullpage](https://user-images.githubusercontent.com/1706326/122956013-ee2af780-d380-11eb-83f2-fc7c304193ef.gif)

Read the [use of fullPage.js Extensions](https://github.com/alvarotrigo/fullPage.js#use-extensions) before using the water effect option.

- [Live demo](http://alvarotrigo.com/fullPage/extensions/water-effect.html)
- [Option](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#option)
  - [Water Effect Options](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#options)
- [Applying it to specific sections and directions](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#applying-it-to-specific-sections-and-directions)
- [Disabling it on mobile](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#disable-on-mobile)
- [Methods](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#methods)
- [Callbacks](https://github.com/alvarotrigo/fullPage.js/wiki/Extension-Water-Effect#callbacks)

## Option

| Option  | Description |
| ------------- | ------------- |
| **waterEffect**  <br><sub>type:[Boolean/Text]</sub>| (default `false`). [Extension of fullPage.js](http://alvarotrigo.com/fullPage/extensions/). Possible values are `true`, `false`, `sections` or `slides`. Defines whether or not to use the water effect on sections / slides.  |
| **waterEffectOptions:**  <br><sub>type: Object</sub>| (default: `{ animateContent: true, animateOnMouseMove: true, speed: 700}`). Allows to configure the parameters for the water effect when using the option `waterEffect:true`.  |

### Water Effect Options

You can see them in action [in the demo page](http://alvarotrigo.com/fullPage/extensions/water-effect.html)

Description of the configurable options available within the option `waterEffectOptions`:

| waterEffectOptions  | Description |
| ------------- | ------------- |
| **animateContent**   <br><sub>type: Boolean</sub>| (default `true` ) defines whether or not to animate and fade the sections/slides content when the background animation takes place. |
| **animateOnMouseMove**   <br><sub>type: Boolean</sub>| (default `true`) determines if there will be a small water animation on mouse move or not. |
| **speed**   <br><sub>type: number</sub>| (default `700`) defines the speed in milliseconds for the water animation effect. |

## Applying it to specific sections and directions
If you want to apply the effect only on certain sections or directions you can add the attribute `data-water` on the sections where you want to apply it. The attribute accepts the following values: `all`, `up`, `down`.

For example, if you only want to have the water effect on the first section when scrolling down you can use data-water="down" on the first section element.

```html
<div id="fullpage">
    <div class="section" data-water="down">Section 1</div>
    <div class="section">Section 2</div>
</div>
```

## Disable on mobile
You can disable the effect based on the screen dimensions in the same way that you can disable fullPage.js snap effect. 
Use the [responsive options available in fullPage.js](https://github.com/alvarotrigo/fullPage.js#options): `responsiveWidth` or `responsiveHeight`, where you define a threshold in pixels.

```js
new fullpage('#fullpage', {
    waterEffect: true,

    // disabling fullpage and water effect under 1000px width
    responsiveWidth: 1000
}
```

## Methods
You can see them in action [in the demo page](http://alvarotrigo.com/fullPage/extensions/water-effect.html)

### setOption(optionName, value)
Sets a value for a given option. `optionName` can be any of of the options available in `waterEffectOptions`. (`animateContent`, `animateOnMouseMove`, `speed`).

```js
//changing the value for the property `speed`
fullpage_api.waterEffect.setOption('speed', 6000);

//changing the value for the property `color`
fullpage_api.waterEffect.setOption('animateContent', false);
```
---


### turnOn()
Enables the water effect. Useful if you need to enable it dynamically at a certain point in time.

```js
fullpage_api.waterEffect.turnOn();
```
---
### destroy()
Turns off the water effect.
```js
fullpage_api.waterEffect.destroy();
```
