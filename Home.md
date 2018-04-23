# Techs

This [NodeJS](https://nodejs.org/api/documentation.html) app is based on [Express](http://expressjs.com/en/4x/api.html), [Nunjucks](https://mozilla.github.io/nunjucks/templating.html) (server-side templates), and the full [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder) combo on top of a relational database (tested with SQLite & PostgreSQL). There's also [Winston](https://github.com/winstonjs/winston) for logging and [JSDoc](http://usejsdoc.org/) for documentation. Things are kept simple on the client-side, with mostly just [Bootstrap](http://getbootstrap.com/components/) (in [Bootflat](http://bootflat.github.io/documentation.html) flavour) and CSS enhanced by [CSSNext](http://cssnext.io/features/). [Webpack](https://webpack.js.org/) is set up to build the CSS & JS.

The code takes advantage of the [async/await syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) to make asynchronous code look cool, and in general follows the [Standard JS](http://standardjs.com/) style.

# Sources documentation

[JSDoc is available here](https://alakajam-team.github.io/alakajam/) (the most interesting part being [the DB models](https://alakajam-team.github.io/alakajam/module-core_models.html))

# Architecture layers

[[images/layers-v2.png]]

# Database model

Here's the general plan for the database model (subject to change!):

[[images/model.png]]

# Client side code

Most of the action happens server-side, so the site is fairly light on client-side JavaScript. Try to make things work without JS where humanly possible. This is not just good for accessibility, but also for responsiveness (no need to wait for JS to load) and SEO.

We aim to support all ES5-compliant browsers (IE9 and up), see [caniuse.com](http://caniuse.com/#feat=es5). [Babel](https://babeljs.io/) is used to compile modern JavaScript (see the [env preset](https://babeljs.io/docs/plugins/preset-env)) into ES5, and [babel-polyfill](https://babeljs.io/docs/usage/polyfill) provides missing classes and prototype methods.

[Webpack](https://webpack.js.org/) is used to bundle all custom scripts (as opposed to third-party scripts) into a standalone file. The entry point is `/assets/js/site.js`.

The general strategy of triggering JavaScript enhancements in a page is through classes (prefixed with `js-`), using `data-` attributes to pass additional parameters if necessary. For example, if you wanted to create a JavaScript component `foo`, you'd invoke it as follows:

```html
  <div class="js-foo" data-js-foo-param="{{ getFooParam }}"></div>
```

Then write your script, as a module that exports a single function:

```js
/* eslint-env jquery */

module.exports = function foo () {
  $('.js-foo').each(function () {
    const param = $(this).attr('data-js-foo-param')
    ...
  })
}
```

Finally, add it to `site.js`:

```js
  require('./bar/foo.js')()
```

Do not use inline `<script>` elements. These scripts can't be processed by Babel, Uglify and ESLint, which makes them inefficient, hard to maintain, and prone to breakage.