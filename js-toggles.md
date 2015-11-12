# Toggles

Toggles are a javascript library of `data-` attributes that allow us to turn things on and off. No CSS classes are required for the library to work. They can be used for accordions, tabs, modals, drawers and more bespoke integrations.

The minimum requirements for a toggle to work are:

- `data-toggle-action`
- `data-toggle`
- `data-toggle-id`

There are three more additional data options that can be added for more advanced features.

- `data-toggle-activate`
- `data-toggle-deactivate`
- `data-toggle-group`

Toggles will add or remove a class of `.is-active` to both the trigger and the target element(s) it affects.

## Basic example

Here is the most basic example using a toggle. This example will toggle the `.is-active` class on the trigger and target element element when the target is pressed.

```html
<h3 data-toggle-action="toggle" data-toggle="content-box">A target title</h3>
<div data-toggle-id="content-box">This is some content that is toggled.</div>
```

## Options
### Options for targets
#### `data-toggle-action` (required)
**This is a required data attribute.**. This should be placed on trigger. This determines what the click will do. It accepts three options:

- toggle
- activate
- deactivate

#### `data-toggle-id`
**This is a required data attribute.** This should be placed on content you wish to toggle. This will allow us to link the trigger and the target element together. For most cases this should be a unique value. You can have two elements with the same toggle id on a page but keep in mind a trigger referencing this will affect both elements.

#### `data-toggle`
This should be placed on the trigger. It should reference the id you wish to toggle. You can place multiple ids in this attribute by comma separating them. For example `data-toggle="content-box"` or `data-toggle="modal, overlay"`.

`data-toggle` is a short cut for applying both `data-toggle-activate` and `data-toggle-deactivate` to a trigger. For example `data-toggle="content-box"` is the same as `data-toggle-activate="content-box" data-toggle-deactivate="content-box"`.

This field is not required but one of the following are for the toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.

####`data-toggle-activate`
This should be placed on the trigger. It should reference the id you wish to toggle. You can place multiple ids in this attribute by comma separating them. For example `data-toggle-activate="content-box"` or `data-toggle-activate="modal, overlay"`.

Toggle activate will only apply the `.is-active` class. If the trigger is pressed again it will not remove the ‘`.is-active` class.

This field is not required but one of the following are for the toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.

####`data-toggle-deactivate`
This should be placed on the trigger. It should reference the id you wish to toggle. You can place multiple ids in this attribute by comma separating them. For example `data-toggle-deactivate ="content-box"` or `data-toggle-deactivate ="modal, overlay"`.

Toggle deactivate will only remove the `.is-active` class. If the trigger is pressed again it will not add the ‘`.is-active` class.

This field is not required but one of the following are for the toggle to work – `data-toggle`, `data-toggle-activate` or `data-toggle-deactivate`.

#### `data-toggle-group`
Groups are used when you want to toggle the `is-active` class on multiple elements using one trigger. The most common use for this is in accordions and tabs. This can be applied to either triggers, target elements or a combination (although not recommended).

If a trigger is pressed it will be activated. When `data-toggle-group` is present on a set of triggers, all others will be deactivated.

The `data-toggle-group` requires a unique value that is applied to several items.

An example of an accordion using toggle group is:

```html
<h3 data-toggle-action="toggle" data-toggle="content-box-1" data-toggle-group="content-boxes-triggers">A target title</h3>
<div data-toggle-id="content-box-1" data-toggle-group="content-boxes">This is some content that is toggled.</div>
<h3 data-toggle-action="toggle" data-toggle="content-box-2" data-toggle-group="content-boxes-triggers">A target title</h3>
<div data-toggle-id="content-box-2" data-toggle-group="content-boxes">This is some content that is toggled.</div>
```

Notice we are using two separate groups for triggers and target elements. This is because only one `.is-active` class available for each group. We need both the trigger and target element to be activated so require separate groups.

## Examples
Examples are available with the demo folder of chopchop.