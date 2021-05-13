# Settings for ytbm

## Information

ytbm has some settings, stored in JSON format and are configurable.

## Table

Setting|Default|Explanation
-|-|-
channelLogoWidth | 125 | Channel picture width
useRGBAgradient | true | Use Gradients
rgbaGradient1 | (object) | Represents the first gradient if gradients are enabled.
rgbaGradient2 | (object) | Represents the second gradient if gradients are enabled.
rgbaGradient[1 or 2].color | 0, 0, 0 | RGB color
rgbaGradient[1 or 2].opacity | 0.2 | Can be a number from 0 to 1
fixButtonStyle | true | Fixes button styling when enabled
tabsOnBanner | true | Enables tabs on banner. Experimental for now.
consoleColor | lightblue | Console information from ytbm will begin with this color.

## Raw default settings

```js
// Settings in JSON format.
var ytbSettings = {
    "channelLogoWidth": "125",
    "useRGBAgradient": true,
    "rgbaGradient1": {
        "color": "0, 0, 0", // rgb color
        "opacity": "0.2" // from 0 to 1
            // this creates the rgba(0, 0, 0, 0.2) below
    },
    "rgbaGradient2": {
        "color": "0, 0, 0", // rgb color
        "opacity": "0.5" // from 0 to 1
            // this creates the rgba(0, 0, 0, 0.5) below
    },
    "fixButtonStyle": true,
    "tabsOnBanner": true,
    "consoleColor": "lightblue"
};
```