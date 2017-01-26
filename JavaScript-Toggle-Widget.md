## Options

### Action

`toggle` switches back and forth between `activate` and `deactivate` applies `is-active` to `target`.

```js
default: 'toggle'
options: 'toggle', 'activate', 'deactivate'
```

### Target

`target` a CSS selector.

```js
default: ''
options: jQuery selector
```

### Target Callback

`target-callback` is for when you need to call back to a selector but not have the selector cascade to its target.