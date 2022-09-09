This guide will give a brief introduction on editing the item page. For a more in depth understanding of how this works go through the [Angular JS Tutorial](https://docs.angularjs.org/tutorial).
> A word of caution, modifying the item page will effect all of the item templates

The item page is found at `components\item\item.html` and contains the scaffold which each item template/options are loaded into.

## Useful variables
There are use main variables to work with for data on the item page
* `$ctrl.item` - This variable holds the current item record retrieved from the `services\itemDataService.js`. The current item is populated based on the URL, for instance `https://bumby-wool.github.io/builder/#!/items/pants` selects the `pants` record from the itemDataService.
* `$ctrl.selectedVariant` - This variable holds the currently selected variant of the current item. The default is the first variant in the variant list for this item.