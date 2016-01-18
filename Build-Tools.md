# Build Tools (General)

## Setup
1. Run `npm install` to install packages.

## Tasks (Can run these instead of Gulp Tasks to save using `./node_modules/.bin/`)
* `npm run watch` - runs `bower install && ./node_modules/.bin/gulp`
* `npm run watch-dev` - runs `bower intall && ./node_modules/.bin/gulp --dev`
* `npm run build` - runs `bower install && ./node_modules/.bin/gulp build`
* `npm run build-production` - runs `bower install && ./node_modules/.bin/gulp build --production`

# Gulp File

Standardised gulpfile.js for all projects.

## Features
* Sass
 * Compiling
 * Autoprefixer
 * Sourcemaps (if `npm run build`)
 * Minification (if `npm run build-production`)
 * Combine Media Queries (if `npm run build-production`)
* JS
 * Compiling
 * Sourcemaps (if `npm run build`)
 * JSHint Error Reporting
 * Uglify (if `npm run build-production`)
* Images
 * Compiling (only changed files)
 * Lossless Optimisation (if `npm run build-production`)
* Fonts
 * Compiling
* Browser Sync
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