### Dependencies
- jQuery
- jQuery UI (just widget)

### How to use
To use toggles you must include the following files on your page.
- chop.base.widget.js
- [chop.toggle.widget.js](https://github.com/getchopchop/chopchop/wiki/JavaScript-Toggle-Widget-Options) (requires base)
- chop.collapsible.widget.js (requires base & toggle)

### Cascading Options

Any option that is passed in when initialising the widgets via javaScript can be overridden on the local element level. (All `data-cc-` attributes will always override any options set via javaScript).