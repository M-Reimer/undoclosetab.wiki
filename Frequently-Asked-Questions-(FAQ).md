- [Why can't you swap the mouse buttons (I want to have the list of recently closed tabs on my left mouse button)](#why-can-t-you-swap-the-mouse-buttons--i-want-to-have-the-list-of-recently-closed-tabs-on-my-left-mouse-button-)


# Why can't you swap the mouse buttons (I want to have the list of recently closed tabs on my left mouse button)

One of the main selling points of my Add-on is to have **both**, one click restore of the most recently closed tab and the menu to choose recently closed tabs from.

The only way to have this is to use two features of the Firefox WebExtensions API. The [browserAction.onClicked](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/browserAction/onClicked) listener for the "one click restore" and the [menus](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/menus) API to place the list of recently closed tabs.

Mozilla does not allow to open the menu with anything but the right mouse button (hard coded by Mozilla as this is the operating system standard. No Add-on can change this!) and on the other hand the browserAction.onClicked listener is not called for the right mouse button:

> https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/browserAction/onClicked#Parameters
>
> Note that the right-click is not supported because Firefox consumes that click to display the context menu before this event is triggered.

So to have both, there is only one technically possible option:
* Left click restores the most recently closed tab using the "browserAction.onClicked" listener
* The list of recently closed tabs is added to the browserAction's context menu to be opened with right click

## But Add-on XY does exactly that (open a list of recently closed tabs with left click)

To do this, what they do is to "emulate" a menu using the [browserAction popup window feature](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/browserAction/setPopup). Doing it this way allows to have the menu on the left mouse button but makes it technically impossible to have the "single mouse button restore" of the most recently closed tab as adding a popup window disables the browserAction.onClicked listener:

> https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/browserAction/onClicked
> 
> Fired when a browser action icon is clicked. This event will not fire if the browser action has a popup.

This would basically remove one of my main selling points and so is no option for me.
