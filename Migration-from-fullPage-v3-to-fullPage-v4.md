fullPage.js v4 is almost fully compatible with fullPage.js v3.

<details>
  <summary>Click to expand!</summary>
  
  ## Heading
  1. A numbered
  2. list
     * With some
     * Sub bullets
</details>
## Breaking changes
These are the main breaking changes:

### 1. The option `verticalCentered` is no longer creating a wrapper

It uses flexbox to align the content vertically instead of `display: table-cell`.

#### fullPage.js v3

```css
.fp-section.fp-table, .fp-slide.fp-table {
    display: table;
    table-layout:fixed;
    width: 100%;
}
.fp-tableCell {
    display: table-cell;
    vertical-align: middle;
    width: 100%;
    height: 100%;
}
```

```html
<div class="section fp-table" style=""height: 503px;">
   <div class="fp-tableCell" style="height: 503px;"> <!-- dynamically created wrapper -->
      Vertically centerd
   </div>
</div>
```

#### fullPage.js v4

```css
.fp-table{
    display: flex;
    flex-direction: column;
    justify-content: center;
    width: 100%;
}
```

```html
<div class="section fp-table">
   Vertically centerd
</div>
```
---

### 2. Extensions for v3 won't be compatible with v4

The way the license is validated has changed and most extension have suffered from changed to adapt them to the new version 4.

Nevertheless, there will be a 50% discount for previous customers and those who purchased extensions in the past 3 months will be able to update for free. (We are still working on this, so the update won't be available right away)

---

### 3. The option `fitToSectionDelay` has been removed

fullPage.js v4 will make use of CSS snaps to fit sections automatically when using the option `fitToSection: true`.
This makes the use of `fitToSectionDelay` unnecessary and unfeasible to implement. 

---

### 4. Sections & Slides are no longer using `height` 

fullPage.js v3 sections/slides using an inline attribute with the height of the viewport. (`height="850px"`).
fullPage.js v4 sections/slides will now be using the automatically calculated value of `100vh` or `100%` (if `scrollOverflow` is necessary). 

---

### 5. The option `v2compatible` has been removed.

This option was providing full compatible support for callbacks using the signature/params of fullpage.js version 2. 

---

### 6. ScrollOverflow option won't require an external file

fullPage.js v3 required the [`scrolloverflow.min.js` file](https://github.com/alvarotrigo/fullPage.js/blob/3.1.2/vendors/scrolloverflow.min.js) on top of fullpage.js to use this feature.

fullPage.js v4 won't require this external file anymore. Saving the additional 37Kb and creating a better user experience by using the default scrolling bar.

---

### 7. The option `scrollOverflowOptions` has been removed

Because fullPage.js won't use the external vendor anymore, this option was also removed.

---

### 8. Support for IE 9 has been dropped

No comments :)
Feel free to use [fullPage.js v3](https://github.com/alvarotrigo/fullPage.js/tree/3.1.2) if you need support for legacy web browsers.

---

# New features in fullPage.js v4

### 