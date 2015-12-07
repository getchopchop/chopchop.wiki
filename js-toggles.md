# Toggles

Toggles are a javascript library of `data-toggle` attributes that allow you to turn things on and off (or activate and deactivate). No CSS classes are required for the library to work. They can be used for accordions, tabs, modals, drawers and more bespoke integrations.

During this document we will refer to triggers and target elements. Triggers are the elements that are interacted with, target elements are what they affect. For most examples triggers will be buttons and target elements will be the content.

## How to use
To use toggles you must include `chopchop.lib.js` to your page. You must then initiate it using the following code:

```js
(function() {
    var toggle = new ChopChop.Toggle('body');
})();
````