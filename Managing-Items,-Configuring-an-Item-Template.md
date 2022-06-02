**Previous Step:** [Creating an Item Template](https://github.com/Bumby-Wool/builder/wiki/Managing-Items,-Creating-an-Item-Template)

## Configuring an Item Template

### 1. Identify the SVG Element
Find a `<path>` element within the SVG which you have not yet configured
Then add `style="fill:red"` to the path element to help identify it
> Sometimes there are paths that do not show up when you fill them with red. These paths can just be ignored

**Example**

For the `testpants` item after adding the red styling to the first path we can save the `testpants-svg.html` file and refresh the page to see what SVG element is highlighted in red.

![code](https://user-images.githubusercontent.com/2077589/171685433-a53957f8-781b-41a6-932a-5e0510bc54a2.png)

![screenshot](https://user-images.githubusercontent.com/2077589/171684927-f8e387ee-5346-48e8-90ed-ae8d978feef3.png)

### 2. Give the SVG Element an ID
Now that you know what part of the item that path element is replace the `style="fill:red"` with `ng-style="$ctrl.getSelectedOptionStyle('<MY-ELEMENT-ID>')"` where **<MY-ELEMENT-ID>** is a unique id for this element. The id should not use spaces/special characters and should be unique, not repeat within the same SVG.

**Example**

The red element in the above screenshot shows that the path element highlighted is the waistband of the `testpants` item so I'll replace `style="fill:red"` with `ng-style="$ctrl.getSelectedOptionStyle('waistband')"`.

![image](https://user-images.githubusercontent.com/2077589/171688037-258ebf49-b8f3-418e-bb94-6f65ac7dc719.png)

### 3. Connect SVG Element to Item Definition
Now we need to connect the element with a color option from the item definition you started in the earlier step. To do this go back to the `itemDataService.js` file.

#### Create or select a Variant Object
Add a Variant Object to the Item if one does not already exist for the element you are configuring. If a variant for this element already exists then use that variant for the next step.

**Variant Object**
```
{
    label: "Variant Name",
    options: [],
    extras: []
}
```
Learn more about [Variant Object Properties](https://github.com/Bumby-Wool/builder/wiki/Managing-Items,-Item-Property-Definitions#variant-object-properties)

**Example**

Since the `testpants` item does not have a variant yet add a new one. We'll give the variant the label of "Hemmed" since that is one of the variants we want for our `testpants` item.
```
angular.module('bumbyApp')
    .factory('itemData', function () {
        return [
            {
                title: "Test Pants",
                link: "/items/testpants",
                image: "resources/Baby-Standard-Pants-Mild-Tapered-Hemmed-Main.png",
                variants: [
                    {
                        label: "Hemmed",
                        options: [],
                        extras: []
                    },
                ]
            },
            {
                title: "Diaper Cover",
```

#### Add the Option Object
Next we add an Option object to the variant. To learn more about the difference between adding this object to the options vs. extras see [Variant Object Properties](https://github.com/Bumby-Wool/builder/wiki/Managing-Items,-Item-Property-Definitions#variant-object-properties).

**Option Object**
```
{ label: "My Option", elements: ["MY-ELEMENT-ID"] }
```
Learn more about [Option Object Properties](https://github.com/Bumby-Wool/builder/wiki/Managing-Items,-Item-Property-Definitions#option-object-properties)

**Example**

We will now add the waistband option to the Hemmed variant we created. We'll make the option label to be "Waist" which will be displayed on the item page. In the elements array we'll place `"waistband"` because that is the element ID from the SVG which we want this option to control.
```
angular.module('bumbyApp')
    .factory('itemData', function () {
        return [
            {
                title: "Test Pants",
                link: "/items/testpants",
                image: "resources/Baby-Standard-Pants-Mild-Tapered-Hemmed-Main.png",
                variants: [
                    {
                        label: "Hemmed",
                        options: [
                            { label: "Waist", elements: ["waistband"] }
                        ],
                        extras: []
                    },
                ]
            },
            {
                title: "Diaper Cover",
```
Now if we save the file and refresh the page we will see that the Waist option is on the right side and controls the color of the waistband SVG element

![image](https://user-images.githubusercontent.com/2077589/171696425-e01949b3-7d83-4493-9691-728a5e4dcb65.png)

Continue repeating these steps on this page until you have configured all of the elements in the SVG into the Item Object Definition.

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