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

## Basics

The minimum requirements for a toggle to work are:

- `data-toggle-action`
- `data-toggle`
- `data-toggle-id`

There are three more additional data options that can be added for more advanced features.

- `data-toggle-activate`
- `data-toggle-deactivate`
- `data-toggle-group`

Toggles will add or remove a class of `.is-active` to both the trigger and the target element(s) it affects.

### Basic example

Here is the most basic example using toggles. This example will toggle the `.is-active` class on the trigger and target element when the target is pressed.

```html
<h3 data-toggle-action="toggle" data-toggle="content-box">A target title</h3>
<div data-toggle-id="content-box">This is some content that is toggled.</div>
```

## Options
For toggles to work the following must be required:

- `data-toggle-action` on the trigger
- `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate` on the trigger
- `data-toggle-id` on the target element

### data-toggle-action (required)
**This is a required data attribute.**. This should be placed on trigger. This determines what the click will do. It accepts three options:

- toggle – This will apply or remove the `.is-active` class depending on the current state.
- activate – This will only apply the `.is-active` class.
- deactivate – This will only remove the `.is-active` class.

### data-toggle-id
**This is a required data attribute.** This should be placed on target element. This will allow you to link the trigger and the target element together.

For most cases this should be a unique value. You can have two elements with the same toggle id on a page but keep in mind a trigger referencing this will affect both elements.

### data-toggle
*This data attribute is not required but one of the following are for a toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.*

This should be placed on the trigger. It should reference the `data-toggle-id` you wish to toggle. You can place multiple ids in this attribute by comma separating. For example `data-toggle="content-box"` or `data-toggle="modal, overlay"`.

`data-toggle` is shorthand for applying `data-toggle-activate` and `data-toggle-deactivate` to a trigger. For example `data-toggle="content-box"` is the same as `data-toggle-activate="content-box" data-toggle-deactivate="content-box"`.

### data-toggle-activate
*This data attribute is not required but one of the following are for a toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.*

This can be place on either triggers or target elements. It should reference the `data-toggle-id` you wish to activate. You can place multiple ids in this attribute by comma separating them. For example `data-toggle-activate="content-box"` or `data-toggle-activate="modal, overlay"`.

Toggle activate will only apply the `.is-active` class. If the trigger is pressed again it will not remove the `.is-active` class.

Toggle activate allows you to cascade the activation of target elements. They can be place on either triggers or target elements. If placed on a target element, once that is activated (via a trigger) it will also activate anything inside this tag. An example of this is:

```html
<h3 data-toggle-action="toggle" data-toggle-activate="content-box">A target title</h3>
<div data-toggle-id="content-box" data-toggle-activate="another-content-box">This is some content that is toggled.</div>
<div data-toggle-id="another-content-box">This is some content that is toggled.</div>
```

### data-toggle-deactivate
*This data attribute is not required but one of the following are for a toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.*

This should be placed on the trigger. It should reference the `data-toggle-id` you wish to toggle. You can place multiple ids in this attribute by comma separating them. For example `data-toggle-deactivate ="content-box"` or `data-toggle-deactivate ="modal, overlay"`.

Toggle deactivate will only remove the `.is-active` class. If the trigger is pressed again it will not add the ‘`.is-active` class.

Toggle deactivate allows you to cascade the activation of target elements. They can be place on either triggers or target elements. If placed on a target element, once that is deactivate (via a trigger) it will also deactivate anything inside this tag. An example of this is:

```html
<h3 data-toggle-action="toggle" data-toggle-deactivate="content-box">A target title</h3>
<div data-toggle-id="content-box" data-toggle-deactivate="another-content-box">This is some content that is toggled.</div>
<div data-toggle-id="another-content-box">This is some content that is toggled.</div>
```

### data-toggle-group
Groups are used when you want to toggle the `.is-active` class across multiple elements. Groups only allow one element to be active at a time.

The most common use for groups is for accordions and tabs. Groups can be applied to either triggers, target elements or a combination (although not recommended). If a trigger is pressed it will be activated. When `data-toggle-group` is present, it will deactivate all other elements that are part of that group.

The `data-toggle-group` requires a unique value that is applied to at least 2 elements.

An example of an accordion using toggle group is:

```html
<h3 data-toggle-group="content-boxes-triggers" data-toggle-action="toggle" data-toggle="content-box-1">A target title</h3>
<div data-toggle-group="content-boxes" data-toggle-id="content-box-1">This is some content that is toggled.</div>
<h3 data-toggle-group="content-boxes-triggers" data-toggle-action="toggle" data-toggle="content-box-2">A target title</h3>
<div data-toggle-group="content-boxes" data-toggle-id="content-box-2">This is some content that is toggled.</div>
```

Notice we are using two separate groups for triggers and target elements. This is because groups only allow one element to have an `is-active` class. This means we need to treat triggers and target elements as separate groups so both have an `.is-active` class applied.

## Examples
Examples are available with the demo folder of chopchop.

## Thoughts for future
- How to activate toggles may change.
- Should we assume action is toggle unless otherwise stated?
- Add a layer to simplify tabs and accordions.