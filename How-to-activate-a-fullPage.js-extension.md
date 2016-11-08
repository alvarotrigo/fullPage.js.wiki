1. Access the URL that was sent to your email address when purchasing the extension.
1. Fill the required data to obtain the activation key
1. Then add the activation key for the specific extension by adding an option in the fullpage.js initialization with the form `nameOfExtension: key`:

For example: 

```javascript
$('#fullpage').fullPage({
    fadingEffect: true,
    fadingEffectKey: 'ACTIVATION KEY SHOULD BE HERE',
});
```

Same for the rest of extensions if you are using them. 
These are are all the extension key options at the moment:

- `fadingEffectKey`
- `offsetSectionsKey`
- `responsiveSlidesKey`
- `continuousHorizontalKey`
- `interlockedSlidesKey`
- `scrollHorizontallyKey`
- `resetSlidersKey`
- `offsetSectionsKey`

Remember the use of extensions requires the use of `jquery.fullpage.extensions.min.js`  instead of the usual fullPage.js file (`jquery.fullpage.js`) as explained in the [use of extensions](https://github.com/alvarotrigo/fullPage.js#use-extensions).