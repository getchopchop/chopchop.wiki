## Toggles

Toggles are a javascript library of `data-cc-toggle-` attributes that allow you to toggle classes on and off (or activate and deactivate). No CSS classes are required for the library to work its all done using the `data-cc-toggle-` attributes. They can be used for simple show/hide toggles, accordions, tabs, modals, drawers and more bespoke integrations.

During this document we will refer to triggers and target elements. Triggers are the elements that are interacted with. Target elements are that they will affect. For most examples triggers will be buttons and target elements will be the content.

When the target elements are activated, the class `is-active` is applied. You can then use the `.u-toggle` CSS pattern within Chop Chop to show/hide what you need. The default will just do `display: none;` to `display: block;` but sometimes it is also super handy to animate heights on an element, this can be done by just editing the SASS rather than in the javaScript as it gives us greater flexibility on how we display the content.

### Dependencies
- jQuery
- jQuery UI (just widget)

### How to use
To use toggles you must include the following files on your page.
- chop.base.widget.js (required for all)
- chop.toggle.widget.js
- chop.collapsible.widget.js (requires toggle)

### Cascading Options

Any option that is passed in when initialising the widget via javascript can be overridden on the local element level. (All `data-` attributes will always override any options set via javascript).