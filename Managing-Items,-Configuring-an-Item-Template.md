**Previous Step:** [Creating an Item Template](https://github.com/Bumby-Wool/builder/wiki/Managing-Items,-Creating-an-Item-Template)

## Configuring an Item Template
Follow the `Adding Color Options to the SVG` and `Additional Options (Extras) to the SVG` sections below to integrate the item options with the SVGs elements

## Adding Color Options to the SVG
1. Find the `<path>` elements within the SVG
2. Add `style="fill:red"` to the path element to help identify it
> Sometimes there are paths that do not show up when you fill them with red. These paths can just be ignored

**Example**

For the `testpants` item after adding the red styling to the first path we can save the `testpants-svg.html` file and refresh the page to see what SVG element is highlighted in red.

![code](https://user-images.githubusercontent.com/2077589/171685433-a53957f8-781b-41a6-932a-5e0510bc54a2.png)

![screenshot](https://user-images.githubusercontent.com/2077589/171684927-f8e387ee-5346-48e8-90ed-ae8d978feef3.png)

3. Now that you know what part of the item that path element is replace the `style="fill:red"` with `ng-style="$ctrl.getSelectedOptionStyle('<MY-ELEMENT-ID>')"` where **<MY-ELEMENT-ID>** is a unique id for this element. The id should not use spaces/special characters and should be unique, not repeat within the same SVG.

**Example**

The red element in the above screenshot shows that the path element highlighted is the waistband of the `testpants` item so I'll replace `style="fill:red"` with `ng-style="$ctrl.getSelectedOptionStyle('waistband')"`.

![image](https://user-images.githubusercontent.com/2077589/171688037-258ebf49-b8f3-418e-bb94-6f65ac7dc719.png)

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
## Other Useful Techniques
### Creating a Shadowed Area
> An example of this is the inside of a hood on a sweater

1. Copy the `<path>....</path>` element
> There may not be an end tag like `</path>`. In this case copy all of `<path .... />`, the end of the element here is `/>`

2. After the `</path>` of the element you copied create a new line below
3. Paste the `<path>....</path>` element you copied on the new line
4. Add this attribute to the copied path element `style="fill:rgba(0,0,0,0.3);"`

### Hiding an Element
When reusing an SVG for multiple items it may be useful to hide a specific element. For example, the sweater template there is a full zipper/button element and a quarter zip/button element.

To do this add `style="display:none;"` to the element you want to hide
```
<path style="display:none;" >....</path>
```