# ChopChop's - Boilerplate gulpfile.js

Standardised Gulpfile for all projects.

## Features
* Sass
    * Compiling
    * Autoprefixer
    * Sourcemaps (if not `--production`)
    * Minification (if `--production`)
    * Combine Media Queries (if `--production`)
* JS
    * Compiling
    * Sourcemaps (if not `--production`)
    * JSHint Error Reporting
    * Uglify (if `--production`)
* Images
    * Compiling
    * Lossless Optimisation
* Fonts
    * Compiling
* Bower
    * Install components from the bower.json file
* Browser Sync
    * CSS Injecting
    * JS Auto reload page

## Setup
1. Run `$ npm install` to install packages.

## Gulp Tasks
* `$ ./node_modules/.bin/gulp` - Default task, builds assets, starts watching directories for changes.
* `$ ./node_modules/.bin/gulp build` - Rebuilds all assets (inc bower_components).
* `$ ./node_modules/.bin/gulp watch` - starts watching directories for changes.

### Task Options
* `--name=<YOURNAME>` - sets you name for use with browser sync.
* `--production` - minifies files, combines media queries, turns off sourcemaps.

## Dependencies
* [gulp](https://www.npmjs.com/package/gulp)
* [gulp-sass](https://www.npmjs.com/package/gulp-sass)
* [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
* [gulp-jshint](https://www.npmjs.com/package/gulp-jshint)
* [jshint](https://www.npmjs.com/package/jshint)
* [gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin)
* [gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css)
* [gulp-combine-mq](https://www.npmjs.com/package/gulp-combine-mq)
* [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
* [gulp-bower](https://www.npmjs.com/package/gulp-bower)
* [gulp-clip-empty-files](https://www.npmjs.com/package/gulp-clip-empty-files)
* [gulp-util](https://www.npmjs.com/package/gulp-util)
* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
* [gulp-changed](https://www.npmjs.com/package/gulp-changed)

## To Do
* Features
 * Cache
 * Error Handling (Plumber)
* Tasks
 * `gulp` - linting, copying assets only
 * `gulp --dev` - linting, copy assets only, browser sync, sourcemaps, 
 * `gulp --production` - sass, smush and copy assets
* Extras
 * Notification on error with details (Line number etc)