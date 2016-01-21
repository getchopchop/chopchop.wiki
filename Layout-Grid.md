# Layout & Grids

## Breakpoint
We use a mixin to write our media queries this is so that we can pass a variable through and easily update the breakpoints through the `_var.scss` file.


### Breakpoint Example

```scss
$screen-xs              : 30em;
$screen-sm              : 35em;
$screen-md              : 52em;
$screen-lg              : 62em;
$screen-xl              : 82em;

$screen-xs-max          : $screen-sm - 0.01em;
$screen-sm-max          : $screen-md - 0.01em;
$screen-md-max          : $screen-lg - 0.01em;
$screen-lg-max          : $screen-xl - 0.01em;

$screen-md-to-lg : $screen-md $screen-md-max;
$screen-height: (min-height 1000px) (orientation portrait);

.header {
  // assume min-width by default
  @include breakpoint($screen-md) {
    padding-top: 1em;
  }
  // set min-width/max-width if both values are numbers
  @include breakpoint($screen-md-to-lg) {
    background-color: red;
  }
  // if one value is a string, assume a feature/value pair
  @include breakpoint(max-width $screen-lg-max) {
    background-color: blue;
  }
  // string tests together within parentheses, assume each item is a feature value pair
  @include breakpoint($screen-height) {
    background-color: tomato;
  }

}
```

#### [The breakpoint mixin can do a lot more as well](http://breakpoint-sass.com/)