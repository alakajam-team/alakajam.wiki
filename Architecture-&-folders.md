## Summary

Alakajam is a website powered by a [NodeJS](https://nodejs.org/api/documentation.html) server. If you have decent knowledge of JavaScript, you should be able to get started quickly. The main techs we use are:

* [TypeScript](https://www.typescriptlang.org/) (extension of the JavaScript language) *(\*)*
* [Express](http://expressjs.com/en/4x/api.html) (web framework)
* [Nunjucks](https://mozilla.github.io/nunjucks/templating.html) (server-side templates)
* [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder)
* [PostgreSQL](https://www.postgresql.org/) (database), although [SQLite](https://www.sqlite.org/index.html) is supported for development
* [Bootstrap](http://getbootstrap.com/components/)/[Bootflat](http://bootflat.github.io/documentation.html) (UI)
* [CSSNext](http://cssnext.io/features/) ("extended" CSS)

The code takes advantage of the [async/await syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) to make asynchronous code look cool. The trickiest part of the sources is the [Bookshelf](http://bookshelfjs.org/) ORM: while it simplifies a lot how database queries are run, it can take some time to get used to.

> *(\*)* You may find that we're not taking advantage of TypeScript that much in practice. That's because the project has been initially coded in JavaScript, then migrated to TS. We aim to improve that little by little.

## File structure

![](https://raw.githubusercontent.com/wiki/alakajam-team/alakajam/images/layers-v3.png)

> NB. Unlike in the schema, the models are now in a single `core/models.js` file.

| Name | Description | See also |
| ------ | ------- | ------ |
| client/ | Custom CSS and JavaScript. All the CSS will be built automatically into a single file thanks to [PostCSS](https://postcss.org/), same with the JS thanks to [Webpack](https://webpack.js.org/). We can use most of the latest CSS/JS features we want thanks to [CSSNext](http://cssnext.io/features/) and Babel respectively. | [Working with client side JavaScript](Working-with-client-side-JavaScript) |
| cypress/ | Set of integration tests based on [Cypress](https://www.cypress.io/). We use [CircleCI](https://circleci.com/gh/alakajam-team/alakajam/tree/master) to run these (and unit tests) to detect regressions in the code automatically. Far from extensive, but still useful. | |
| deployment/ | Scripts & files used on the live server. | |
| githooks/ | Run the `install` script inside to make sure the code style is always validated before you commit code. | | 
| server/articles/ | List of articles to be displayed in the Docs section of the site. | |
| **server/controllers/** | Implements the routes (see `index.js`) and the handling of requests, using [Express](http://expressjs.com/en/4x/api.html). Data is passed to/retrieved from services, then we eventually choose a template to render. | [Working with controllers](Working-with-controllers) |
| **server/core/** | Technical setup and various utilities central to the services, controllers & templates. All the database entities are here in a `models.js` file. |  |
| server/migrations/ | Database migrations. | |
| **server/services/** | The bulk of the logic. Interacts with the database through [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder), exposing features to the controllers. |  |
| **server/templates/** | HTML templates. They are rendered from the controllers, and processed by [Nunjucks](https://mozilla.github.io/nunjucks/templating.html). |  |
| server/test/ | A vague attempt at introducing unit tests. | |
| server/index.ts | The entry point of the application, initializing Express, PostCSS, Webpack etc. |  |
| **static/** | Static assets (pictures, external libraries, etc.) |  |
| config.sample.js | An example configuration file. The one actually used by server upon launch is `config.js` (created automatically if it doesn't exist). | |
