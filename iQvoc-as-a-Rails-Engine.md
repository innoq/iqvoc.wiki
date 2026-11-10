The preferred use of iQvoc is plugging it into a Rails app. There are lots of configuration options available that allow the extension of core functionality.

To use iQvoc as a Rails Engine simply include the following into your `Gemfile`

```ruby
gem 'iqvoc'
```

All models, controllers, views and routes iQvoc brings are automatically available in your app.

## Starting a new app

To make it easier to bootstrap a new Rails app that embeds iQvoc we provide a Rails application template.

You can generate a new Rails app and let the template execute the necessary modifications:

**Note:** The application name has to start with `iqvoc_`, otherwise you have to manually fix generated namespace constants.

    $ wget https://raw.github.com/innoq/iqvoc/master/lib/generators/app/template.rb
    $ rails new iqvoc_foobar -m template.rb

See https://github.com/FND/iqvoc_custom_sample for a simplistic example of a customized iQvoc application.

## Application* Constants

iQvoc defines `ApplicationController` and `ApplicationHelper` in the top-level namespace. At the moment you can't redefine these in your app without running into problems. One option would be to use other names.

Also remember to remove `app/views/layouts/application.html.erb` as iQvoc brings its own application layout file. Or, you can roll your own.

## Asset pipeline

iQvoc uses [Propshaft](https://github.com/rails/propshaft) together with
`jsbundling-rails` (esbuild) and `cssbundling-rails` (Sass). Its JavaScript and
stylesheets are consumed as an npm package, so add iQvoc (and any iQvoc gems
your app uses) to your app's `package.json` and build your bundles into
`app/assets/builds`:

*package.json*
```json
{
  "scripts": {
    "build": "esbuild app/javascript/*.* --bundle --sourcemap --format=esm --outdir=app/assets/builds --public-path=/assets",
    "build:css": "sass ./app/assets/stylesheets/application.scss:./app/assets/builds/application.css --no-source-map --load-path=node_modules"
  },
  "devDependencies": {
    "esbuild": "^0.28.2",
    "sass": "^1.108.1"
  },
  "dependencies": {
    "iqvoc": "github:innoq/iqvoc"
  }
}
```

A typical asset structure looks like this:

```
app/
|-- assets
|   |-- builds
|   `-- stylesheets
|       |-- your_app_name
|       |   `-- _manifest.scss
|       |-- _manifest.scss
|       `-- application.scss
`-- javascript
    |-- your_app_name
    |   `-- manifest.js
    |-- application.js
    `-- manifest.js
```

### JavaScript

`application.js` is the esbuild entry point. It starts Rails UJS and imports
the app's manifest. Starting UJS is the app's job, so keep it out of
`manifest.js`. That way other apps or gems can still import the manifest as a
library.

*app/javascript/application.js*
```js
import Rails from '@rails/ujs'
Rails.start()

import './manifest'
```

*app/javascript/manifest.js*
```js
import 'iqvoc' // resolved through iqvoc's package.json "main"

import './your_app_name/manifest'
```

iQvoc gems that build on other gems (e.g. `iqvoc_skosxl`) already import
iQvoc's manifest, so importing the gem alone is enough.

### Stylesheets

*app/assets/stylesheets/application.scss*
```scss
@import 'manifest';
```

*app/assets/stylesheets/_manifest.scss*
```scss
@import 'iqvoc/app/assets/stylesheets/fontawesome';
@import 'bootstrap-datepicker/dist/css/bootstrap-datepicker3.standalone';

@import 'iqvoc/app/assets/stylesheets/iqvoc/settings/variables';
@import 'iqvoc/app/assets/stylesheets/iqvoc/manifest';

@import './your_app_name/manifest';
```

### Development

`bin/dev` starts the Rails server and the JS and CSS watchers listed in
`Procfile.dev` via foreman:

```
web: bin/rails server
js: npm run build -- --watch
css: npm run build:css -- --watch
```
