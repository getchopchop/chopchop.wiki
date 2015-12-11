# Toggles

Toggles are a javascript library of `data-toggle` attributes that allow you to turn things on and off (or activate and deactivate). No CSS classes are required for the library to work. They can be used for accordions, tabs, modals, drawers and more bespoke integrations.

During this document we will refer to triggers and target elements. Triggers are the elements that are interacted with. Target elements are that they will affect. For most examples triggers will be buttons and target elements will be the content.

When the target elements are activated, the class `is-active` is applied. Chop Chop supplies CSS for accordions, tabs, modals and drawers to display the content. More bespoke integrations will require custom CSS.

## How to use
To use toggles you must include `chopchop.lib.js` to your page. You must then initiate it using the following code:

## How to initialise
```js
(function() {
    // Initialise all of chop chop
    ChopChop.init();
})();
```

Or, to initalise just the toggles:
```js
(function() {
    // Initialise just the toggles
    ChopChop.init({
        toggle: { 
            // Configuration options can go here
        }
    });
})();
```

## Triggers
Options available for triggers:
 * `data-action`: a value of `activate`, `deactivate` or `toggle`. Toggle represents `activate` if the target is already deactivated and `deactivate` if the target is already activated.
 * `data-target`: the id of target element that the action specified in `data-action` should be applied to.
 * `data-trigger-on`: a value of `direct-only`, `indirect-only` or `both` (the default). If `direct-only` is specified, only direct clicks on the element itself (not on one of its children) will trigger the action. Similarly, `indirect-only` will only cause this action to happen if the element is indirectly clicked (via one of its children).

## Target elements:
 * `id`: The unique identifier used in `data-target` on triggers
 * `data-cascade`: One or multiple (comma-separated) ids of other elements that any actions performed on this element should be forwarded onto. An example usage could be a modal window also activating an overlay.

## Simple Toggle Example

```html
<a data-action="toggle" data-target="moose" id="the-trigger">Trigger</a>
<div id="moose" data-cascade="the-trigger">Content</div>
```

## Tab Example

```html
<div class="tabs">
    <div class="is-active tabs__header" id="tab-header1" data-group="tab-header" data-action="activate" data-target="tab-content1">
        <h3>Tab 1</h3>
    </div>
    <div class="is-active tabs__body" id="tab-content1" data-group="tab-content" data-cascade="tab-header1">
        <p>tab 1 content</p>
    </div>
    <div class="tabs__header" id="tab-header2" data-group="tab-header" data-action="activate" data-target="tab-content2">
        <h3>Tab 2</h3>
    </div>
    <div class="tabs__body" id="tab-content2" data-group="tab-content" data-cascade="tab-header2">
        <p>tab 2 content</p>
    </div>
    <div class="tabs__header" id="tab-header3" data-group="tab-header" data-action="activate" data-target="tab-content3">
        <h3>Tab 3</h3>
    </div>
    <div class="tabs__body" id="tab-content3" data-group="tab-content" data-cascade="tab-header3">
        <p>tab 3 content</p>
    </div>
</div>
```

## Accordion Example
Markup is the same as tabs for the js to hook into. The classes are changed for styling purposes only.

```html
<div class="accordion">
    <div class="is-active accordion__header" id="accordion-header1" data-group="accordion-header" data-action="activate" data-target="accordion-content1">
        <h3>Accordion 1</h3>
    </div>
    <div class="is-active tabs__body" id="accordion-content1" data-group="accordion-content" data-cascade="accordion-header1">
        <p>accordion 1 content</p>
    </div>
    <div class="is-active accordion__header" id="accordion-header2" data-group="accordion-header" data-action="activate" data-target="accordion-content2">
        <h3>Accordion 2</h3>
    </div>
    <div class="is-active tabs__body" id="accordion-content2" data-group="accordion-content" data-cascade="accordion-header2">
        <p>accordion 2 content</p>
    </div>
    <div class="is-active accordion__header" id="accordion-header3" data-group="accordion-header" data-action="activate" data-target="accordion-content3">
        <h3>Accordion 3</h3>
    </div>
    <div class="is-active tabs__body" id="accordion-content3" data-group="accordion-content" data-cascade="accordion-header3">
        <p>accordion 3 content</p>
    </div>
</div>
```

## Drawer Example

```html
<a href="#" data-target="drawer-right" data-action="activate">Right drawer</a>

<div class="overlay" id="overlay" data-action="deactivate" data-target="overlay" data-cascade-deactivate="drawer-right"></div>

<div class="drawer drawer--right" id="drawer-right" data-cascade="overlay">
    <div class="drawer__dialog">
        DRAWER CONTENT
    </div>
</div>
```

## Modal Example

```html
<a href="#" data-action="activate" data-target="modal-tab-1">Open modal tab 1</a>
<a href="#" data-action="activate" data-target="modal-tab-2">Open modal tab 2</a>
<a href="#" data-action="activate" data-target="modal-tab-3">Open modal tab 3</a>


<div class="overlay" id="overlay" data-action="deactivate" data-target="modal"></div>

<div class="modal" id="modal" data-cascade="overlay" data-action="deactivate" data-target="modal">
    <div id="modal-tab-1" data-cascade="modal" data-group="modal-tabs">
        Modal tab 1
    </div>
    <div id="modal-tab-2" data-cascade="modal" data-group="modal-tabs">
        Modal tab 1
    </div>
    <div id="modal-tab-3" data-cascade="modal" data-group="modal-tabs">
        Modal tab 1
    </div>
</div>
```

## jQuery Hooks
Here the example is pointing to a search div inside a modal element.
```js
// Activate
jQuery('#modal-search').chopchop('toggle', 'activate');

// Deactivate
jQuery('#modal-search').chopchop('toggle', 'deactivate');

// Toggle
jQuery('#modal-search').chopchop('toggle', 'toggle');
```

You can hook into actions to do other things. Us `chopchop:activate`, `chopchop:deactivate` to do this.

```js
$('#modal').on('chopchop:deactivate', function() {
    alert('Hello');
});
```