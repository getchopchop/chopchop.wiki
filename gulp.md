# ChopChop's - Boilerplate gulpfile.js

Standardised Gulpfile for all projects.

## Features
* Sass
 * Compiling
 * Autoprefixer
 * Sourcemaps (if `--dev`)
 * Minification (if `--production`)
 * Combine Media Queries (if `--production`)
* JS
 * Compiling
 * Sourcemaps (if `--dev`)
 * JSHint Error Reporting
 * Uglify (if `--production`)
* Images
 * Compiling (only changed files)
 * Lossless Optimisation (if `--production`)
* Fonts
 * Compiling
* Bower
 * Install components from the bower.json file
* Browser Sync
 * CSS Injecting
 * JS Auto reload page

## Setup
1. Run `npm install` to install packages.

## Tasks (Can run these instead of Gulp Tasks to save using `./node_modules/.bin/`)
* `npm run watch` - runs `./node_modules/.bin/gulp`
* `npm run watch-dev` - runs `./node_modules/.bin/gulp --dev`
* `npm run build-production` - runs `./node_modules/.bin/gulp build --production`

## Gulp Tasks
* `./node_modules/.bin/gulp` - Default task, builds assets, starts watching directories for changes.
* `./node_modules/.bin/gulp build` - Rebuilds all assets (inc bower_components).
* `./node_modules/.bin/gulp watch` - starts watching directories for changes.

### Task Options
* `--name=<YOURNAME>` - sets you name for use with browser sync.
* `--dev` - enables sourcemaps and browser-sync.
* `--production` - minifies files (img, js, css) and combines media queries.

## Dependencies
* [gulp](https://www.npmjs.com/package/gulp)
* [gulp-util](https://www.npmjs.com/package/gulp-util)
* [del](https://www.npmjs.com/package/del)
* [run-sequence](https://www.npmjs.com/package/run-sequence)
* [gulp-clip-empty-files](https://www.npmjs.com/package/gulp-clip-empty-files)
* [gulp-changed](https://www.npmjs.com/package/gulp-changed)
* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
* [gulp-bower](https://www.npmjs.com/package/gulp-bower)
* [gulp-sass](https://www.npmjs.com/package/gulp-sass)
* [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
* [gulp-combine-mq](https://www.npmjs.com/package/gulp-combine-mq)
* [gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css)
* [jshint](https://www.npmjs.com/package/jshint)
* [gulp-jshint](https://www.npmjs.com/package/gulp-jshint)
* [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
* [gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin)


## To Do
* Features
 * Error Handling (Plumber)
* Extras
 * Notification on error with details (Line number etc)