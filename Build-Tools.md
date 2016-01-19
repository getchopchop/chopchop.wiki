# Build Tools (General)

## Setup
1. Run `npm install` to install packages.

## Tasks (Can run these instead of Gulp Tasks to save using `./node_modules/.bin/`)
* `./node_modules/.bin/gulp watch` - Watch for changes
* `./node_modules/.bin/gulp --dev` - Watch for changes with dev tools enabled (sourcemaps, browser-sync etc)
* `./node_modules/.bin/gulp build` - Build assets
* `./node_modules/.bin/gulp build --production` - Build assets for production (Minified etc)

# Gulp File

Standardised gulpfile.js for all projects.

## Features
* Sass
 * Compiling
 * Autoprefixer
 * Sourcemaps (if `./node_modules/.bin/gulp --dev`)
 * Minification (if `./node_modules/.bin/gulp build --production`)
 * Combine Media Queries (if `./node_modules/.bin/gulp build --production`)
* JS
 * Compiling
 * Sourcemaps (if `./node_modules/.bin/gulp --dev`)
 * JSHint Error Reporting
 * Uglify (if `./node_modules/.bin/gulp build --production`)
* Images
 * Compiling (only changed files)
 * Lossless Optimisation (if `./node_modules/.bin/gulp build --production`)
* Fonts
 * Compiling
* Browser Sync (if `./node_modules/.bin/gulp --dev`)
 * CSS Injecting
 * JS Auto reload page

## Dependencies
* [gulp](https://www.npmjs.com/package/gulp)
* [gulp-util](https://www.npmjs.com/package/gulp-util)
* [del](https://www.npmjs.com/package/del)
* [run-sequence](https://www.npmjs.com/package/run-sequence)
* [gulp-clip-empty-files](https://www.npmjs.com/package/gulp-clip-empty-files)
* [gulp-changed](https://www.npmjs.com/package/gulp-changed)
* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
* [gulp-sass](https://www.npmjs.com/package/gulp-sass)
* [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
* [gulp-combine-mq](https://www.npmjs.com/package/gulp-combine-mq)
* [gulp-cssnano](https://www.npmjs.com/package/gulp-cssnano)
* [jshint](https://www.npmjs.com/package/jshint)
* [gulp-jshint](https://www.npmjs.com/package/gulp-jshint)
* [gulp-uglify](https://www.npmjs.com/package/gulp-uglify)
* [gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin)


# Bower

Bower is a Front-End package manager.

## Features
* Installs components from the bower.json file.

## Dependencies
* [bower](https://www.npmjs.com/package/bower)
* [gulp-bower](https://www.npmjs.com/package/gulp-bower)