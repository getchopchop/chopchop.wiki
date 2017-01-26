## Options

### Action

`toggle` switches back and forth between `activate` and `deactivate` applies `is-active` to `target`.

```js
default: 'toggle'
options: 'toggle', 'activate', 'deactivate'
```

***

### Target

`target` a CSS selector.

```js
default: ''
options: jQuery selector
```

***

### Target Callback

`target-callback` is for when you need to call back to a selector but not have the selector cascade to its target. It allows a selector to be chained, without it having its targets or cascades also called. Most useful for group items to call back to a button or link.

```js
default: ''
options: jQuery selector
```

***

### Trigger

`trigger` type of event. Can also use `trigger-activate` and `trigger-deactivate`. Useful for a tooltip style if using `mouseenter`.

```js
default: 'click'
options: accepts any javascript event, e.g. `mouseenter`, `mouseleave`
```

***

### Trigger Type

`trigger-type` only activate if on element itself, not descendant. Example usage on `.modal` pattern. Prevents bubbling issue.

```js
default: 'all'
options: 'all', 'direct-only'
```

***

### Group

`group` is an arbitrary value that relates elements together. This is useful on `.accordion` or `.tabs` patterns.

```js
default: ''
options: string
```

***

### Stateful

`stateful` boolean to determine whether an element receives `is-active` or `is-inactive` classes. Example is a close button that doesn't need to maintain a state.

```js
default: true
options: boolean(true/false)
```