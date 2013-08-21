# Installation
Download the zip file and unzip it to the /plugins folder. Enable it from the **Plugins** tab in the admin panel.

# Creating a menu
Go to the **Pages** tab and click 'Customize Menus'. You should have a default menu existing there with just one item (a link to the index page). You can either click on it to edit it, or 'Create' to build a new menu.

![custom_menu_1](https://f.cloud.github.com/assets/4363863/1004561/28de9664-0aa5-11e3-9fa8-07a24670d501.png)

The name field provides the name of the menu (alphanumeric, a-z; this will also be the name for the xml file). Clicking +Item will let you add items to this menu, and x will remove said item. Items can be dragged into the desired order, and structured hierarchically by (un)indenting with the left and right arrow links.

![custom_menu_3](https://f.cloud.github.com/assets/4363863/1004563/28e06912-0aa5-11e3-9853-e66900b8e346.png)

## Properties
* Title: label for URL link
* URL: actual URL itself (can be relative to the site or an external link - if the latter, provide the full address)
* Slug: really, the class given to the housing list in the outputted HTML (for CSS styling)
* Target: determines whether the link is opened in the current window, in a new window, etc...

When done, click 'Save Changes' to save your menu.

![custom_menu_6](https://f.cloud.github.com/assets/4363863/1004565/28fc51d6-0aa5-11e3-8e00-d3d10ac15380.png)

For an existing menu, changing the name at the top of the page will automatically rename the menu for you.

# Displaying the menu
## From a page
You can call the following placeholder on your page content to output a menu:
```haxes
(% custom_menu menuname %)
```
Replacing menuname with your menu's name.

## With PHP code
To call the direct PHP function, simply use:
```haxes
<?php get_custom_menu('menuname'); ?>
```

Again, replacing menuname with your menu's name.

## Example output
![custom_menu_7](https://f.cloud.github.com/assets/4363863/1004567/2912c4de-0aa5-11e3-8c5f-9a7c9f5eb1a5.png)

## Note
If you call the PHP function, it is best to wrap it in ``<ul>`` tags so that the nested lists display correctly (this is done automatically for the page placeholders).