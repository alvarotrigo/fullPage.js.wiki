1. Access https://alvarotrigo.com/fullPage/extensions/activationKey.html. (Which is the URL that was sent to your email address when purchasing the extension)
1. Introduce the **license key** that was given to you when purchasing the item. Also in available in your purchase confirmation email.
1. A domain name might be required in order to obtain the **activation key** for your product.
1. Once you have the **activation key** for your extension and domain (generated on the previous steps) you'll need to add an option in the fullpage.js initialization with the form `nameOfExtension + "Key": key`.

For example: 

```javascript
new fullPage('#fullpage', {
    fadingEffect: true,
    fadingEffectKey: 'ACTIVATION KEY SHOULD BE HERE',
});
```

Same for the rest of extensions if you are using them. 
These are are all the extension key options at the moment:

* `fadingEffectKey`
* `responsiveSlidesKey`
* `continuousHorizontalKey`
* `interlockedSlidesKey`
* `scrollHorizontallyKey`
* `resetSlidersKey`
* `offsetSectionsKey`
* `dragAndMoveKey`
* `parallaxKey`

Remember the use of extensions requires the use of [`jquery.fullpage.extensions.min.js`](https://github.com/alvarotrigo/fullPage.js/blob/master/dist/jquery.fullpage.extensions.min.js)  instead of the usual fullPage.js file (`jquery.fullpage.js`) as explained in the [use of extensions](https://github.com/alvarotrigo/fullPage.js#use-extensions).

### What to do for development environments / websites?
No activation key will be required for localhost environments. 
If you need to use it in another external development environment, you can get the activation key for that domain and [ask me](http://alvarotrigo.com/#contact) later for another one once you move it to production.

### License key vs activation key
Both are different keys. 
- You get the **license key** when purchasing any extension. 
- You get the **activation key** when activating your extension for a particular domain (unless using the Business License). In order to generate it you need the **license key**.

The license key is composed by 4 groups of 8 characters each (`XXXXXXXX-XXXXXXXX-XXXXXXXX-XXXXXXXX`) and the activation key has a variable length and it is not composed by separated groups (`XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`)
It is important not to confuse each other. 