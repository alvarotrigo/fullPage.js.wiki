Check the [new fullPage.js Help Center](https://alvarotrigo.com/fullPage/help/) for more detailed questions and answers.

# Index
* [Parallax doesn't work with fullpage.js](#parallax-doesnt-work-with-fullpagejs)
* [jQuery scrollTop function doesn't work](#jquery-scrolltop-function-doesnt-work)
* [jQuery scroll event doesn't work](#jquery-scroll-event-doesnt-work)
* [Is it possible to hide the address bar in mobile phones on landscape](#is-it-possible-to-hide-the-address-bar-in-mobile-phones-on-landscape)
* [Lazyload doesn't work](#lazyload-doesnt-work)
* [My other plugins don't work when using fullPage.js](#my-other-plugins-dont-work-when-using-fullpagejs)
* [My javascript/jQuery events don't work anymore when using fullPage.js](#my-javascriptjquery-events-dont-work-anymore-when-using-fullpagejs)
* [How can I set fullscreen videos/backgrounds](#how-can-i-set-fullscreen-videos--backgrounds)
* [Fullpage.js jumps one section](#fullpagejs-jumps-one-section)
* [Is it possible to scroll automatically through sections/slides?](#is-it-possible-to-scroll-automatically-through-sections--slides)
* [Element gets briefly hidden behind video while scrolling](#element-gets-briefly-hidden-behind-video-while-scrolling)


# Parallax doesn't work with fullpage.js. (Not referring to [the fullPage extension](https://alvarotrigo.com/fullPage/extensions/parallax.html))
**Short answer:** Use the `scrollBar:true` option for fullPage.js or `autoScrolling:false` if you don't want to use the auto-scrolling feature. Or... use `parallax:true` with the [Parallax extension](http://alvarotrigo.com/fullPage/extensions/parallax.html).

**Explanation:** Parallax, as well as many other plugins which depends on the scrolling of the site, listens the [`scrollTop`](https://developer.mozilla.org/en-US/docs/Web/API/Element.scrollTop) property of javascript and the `scroll` event. fullPage.js doesn't actually scroll the site but it changes the `top` or `translate3d` property of the site. Only when using the fullPage.js option `scrollBar:true` or `autoScrolling:false` it will actually scroll the site in a way it is accessible for the `scrollTop` property.

# jQuery scrollTop function doesn't work
Same answer as [Parallax doesn't work with fullpage.js](#parallax-doesnt-work-with-fullpagejs-not-talking-about-the-extension)

# jQuery scroll event doesn't work
Same answer as [Parallax doesn't work with fullpage.js](#parallax-doesnt-work-with-fullpagejs)

Also, consider using the callbacks provided by fullpage.js such as `afterLoad`, `onLeave`, `afterSlideLeave` and `onSlideLeave` detailed [in the docs](https://github.com/alvarotrigo/fullPage.js#callbacks) or the class added to the `body` element containing the active section/slide.

# Is it possible to hide the address bar in mobile phones on landscape
**Short answer:** On iOS you can do that by not using the `anchors` option of fullPage.js or the `data-anchor` attributes.

**Explanation:** Each browser acts in a different way on this matter and it is not possible right now to control the behavior of the address bar by using javascript. You can try to take a look at different `meta` tags.

# Lazyload doesn't work
**Short answer:** Use the `scrollBar:true` option for fullPage.j or you can make use of the [fullpage.js Lazy Load option](https://alvarotrigo.com/fullPage/docs/#lazy-loading) or even use [the callbacks](https://alvarotrigo.com/fullPage/docs/#callbacks) provided by fullPage.js such as `onLeave`, `onSlideLeave`, `afterLoad`, `afterSlideLoad` and `afterRender` to load images. One of those techniques is explained [in this comment](https://github.com/alvarotrigo/fullPage.js/issues/46#issuecomment-26509996). 

**Explanation:** Lazyload techniques, as well as many other plugins that depend on the scrolling of the site, listen to the [`scrollTop`](https://developer.mozilla.org/en-US/docs/Web/API/Element.scrollTop) property of javascript. fullPage.js doesn't actually scroll the site but changes the `top` or `translate3d` property of the site. Only when using the fullPage.js option `scrollBar:true` or `autoScrolling:false` will it actually scroll the site in a way that is accessible for the `scrollTop` property.

# My other plugins don't work when using fullPage.js
**Short answer:** initialize them in the [`afterRender`](https://github.com/alvarotrigo/fullPage.js#afterrender) callback of fullPage.js.

**Explanation:** if you are using options such as `verticalCentered:true` or `overflowScroll:true` of fullPage.js or even horizontal slides, your content will be wrapped inside other elements changing its position in the DOM structure of the site. This way, your content would be consider as "dynamically added content" and most plugins need the content to be originally on the site to perform their tasks.
Using the `afterRender` callback to initialize your plugins, fullPage.js makes sure to initialize them only when fullPage.js has stopped changing the DOM structure of the site. 

# My javascript/jQuery events don't work anymore when using fullPage.js
**Short answer:** If you are using options such as `verticalCentered:true` or `overflowScroll:true` in fullPage.js initialization, or even horizontal slides, then you will have to treat your selectors as dynamic elements and use delegation. (by using things such as [`on`](http://api.jquery.com/on/) from jQuery).
Another option is to add your code in the [`afterRender`](https://github.com/alvarotrigo/fullPage.js#afterrender) callback of fullpage.js

**Explanation:** if you are using options such as `verticalCentered:true` or `overflowScroll:true` of fullPage.js or even horizontal slides, your content will be wrapped inside other elements changing its position in the DOM structure of the site. This way, your content would be consider as "dynamically added content" and most plugins need the content to be originally on the site to perform their tasks.
Using the `afterRender` callback to initialize your plugins, fullPage.js makes sure to initialize them only when fullPage.js has stopped changing the DOM structure of the site. 

# How can I set fullscreen videos/backgrounds
**Short answer:** This has nothing to do with fullPage.js but with CSS knowledge. You should try to find your answers on Google or at  stackoverflow.com.

**Explanation:** fullpage.js provides some examples with [full backgrounds](https://alvarotrigo.com/fullPage/examples/#backgrounds) and [full video backgrounds](https://alvarotrigo.com/fullPage/examples/#video-backgrounds) but it has nothing to do with the use of fullPage.js. It is all about CSS.

# Fullpage.js jumps one section 
**Short answer:** as detailed in the documentation: 
> Be careful! data-anchor tags can not have the same value as any ID element on the site (or NAME element for IE).

**Explanation:** There's no way to avoid the browser's behavior towards the use of anchors in the URL (#) when an element with the `id` or `name` attribute exists in the DOM with the exact same value.

# Is it possible to scroll automatically through sections/slides?
**Short answer:** Yep. Check this [video tutorial](https://www.youtube.com/watch?v=MhZP1AzrVrs) for the automatic vertical scroll or [this topic](https://github.com/alvarotrigo/fullPage.js/issues/532) for the horizontal one.


# Element gets briefly hidden behind video while scrolling
**Short answer:** It is a browser bug. To fix it, apply a `transform3d` property to the element suffering the issue:

```css
.text {
  -webkit-transform: translate3d(0,0,0);
  -ms-transform: translate3d(0,0,0);
  transform: translate3d(0,0,0);
}
```