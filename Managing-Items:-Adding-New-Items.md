## Overview
> While following the steps keep `itemname` consistent, in all lowercase, and without spaces

> Across these sections I use the `<path>` element but these same instructions can be applied to `<polygon>`, `rect`, and other SVG elements

> If you would like to test the item locally before pushing it into GitHub please see the [README_DEVELOPER.md](https://github.com/Bumby-Wool/builder/blob/main/README_DEVELOPER.md) page for more information on running the project on your laptop

### Steps
1. Define the item, see the [Item Object Properties](https://github.com/Bumby-Wool/builder/wiki/Managing-Items:-Object-Property-Definitions) page for more detail
2. Place the item definition object you created into the array at `/services/itemDataService.js`
3. Add a new `itemname`-svg.html file to the folder /components/item/item-templates
4. Open the SVG image file in a text editor and copy the svg element and everything inside of it `<svg>....</svg>`
5. Paste the copied SVG content into the `itemname`-svg.html file you created
6. Follow the `Adding Color Options to the SVG` and `Additional Options (Extras) to the SVG` sections below to integrate the item options with the SVGs elements

## Adding Color Options to the SVG
1. Find the `<path>` elements within the SVG
2. Add `style="fill:red"` to the path element to help identify it
> Sometimes there are paths that do not show up when you fill them with red. These paths can just be ignored
3. Once you know what part of the item that path is for then give it an id to note what 
> These ids should be unique and not repeat within the same SVG
```
<path id="bottomCuff" style="fill:red" ....</path>
```

4. Now that you know what part of the item this path fills you need to tie it a particular option from the item definition you made in the earlier step
5. Replace `style="fill:red"` with the code below
```
ng-style="$ctrl.selectedOptions.colorOption1.patternId"
```
In the example code above it configures the `<path>` to be filled with the color selected for the first option in the options array. To tie the fill of this `<path>` to a different option simply change the number at the end of `colorOption1` to the number of the option in the list.

For example, using the **Example Item** above to tie a `<path>` to the "Collar" option use `colorOption2`
```
<path id="collar" ng-style="$ctrl.selectedOptions.colorOption2.patternId">....</path>
```
and for the "Sleeves" option you would use `colorOption3` because it is the third option in the options array. The sleeves elements may look like this
```
<path id="leftSleeve" ng-style="$ctrl.selectedOptions.colorOption3.patternId">....</path>
<path id="rightSleeve" ng-style="$ctrl.selectedOptions.colorOption3.patternId">....</path>
```
> Tying both left and right sleeves to the same option will control the color of both sleeves from the same color selector

## Additional Options (Extras) to the SVG
Adding the extra options is similar to the process of adding a normal color option.
The main differences are that Extra options are:
* Given their fill color from the `extras` array
* Shown/hidden from the SVG based on a checkbox input from the user

Follow steps 1-4 of **Adding Color Options to the SVG** adn then 
5. Replace `style="fill:red"` with the code below
```
ng-if="$ctrl.selectedOptions.extras.option1.show" ng-style="$ctrl.selectedOptions.extras.option1.color.patternId"
```
> Notice that for extras instead of using `colorOption1` we use `extras.option1.color`. However the pattern of matching the option number with the list stays the same. `extras.option1` for the first extra, `extras.option2` for the second extra, etc.

> Do make sure that when you change options to change both spots it is used, `extras.option2.show` **and** `extras.option2.color.patternId`

Using the **Example Item** for instance, the SVG paths would look like this
```
<path id="leftSleeve" ng-if="$ctrl.selectedOptions.extras.option1.show" ng-style="$ctrl.selectedOptions.extras.option1.color.patternId">....</path>
<path id="rightSleeve" ng-if="$ctrl.selectedOptions.extras.option1.show" ng-style="$ctrl.selectedOptions.extras.option1.color.patternId">....</path>
<path id="centerPocket" ng-if="$ctrl.selectedOptions.extras.option2.show" ng-style="$ctrl.selectedOptions.extras.option2.color.patternId">....</path>
```