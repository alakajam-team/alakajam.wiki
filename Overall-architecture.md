## Summary

This [NodeJS](https://nodejs.org/api/documentation.html) app is based on [Express](http://expressjs.com/en/4x/api.html), [Nunjucks](https://mozilla.github.io/nunjucks/templating.html) (server-side templates), and the full [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder) combo on top of a relational database (tested with SQLite & PostgreSQL). There's also [Winston](https://github.com/winstonjs/winston) for logging and [JSDoc](http://usejsdoc.org/) for documentation. Things are kept simple on the client-side, with mostly just [Bootstrap](http://getbootstrap.com/components/) (in [Bootflat](http://bootflat.github.io/documentation.html) flavour) and CSS enhanced by [CSSNext](http://cssnext.io/features/). [Webpack](https://webpack.js.org/) is set up to build the CSS & JS.

The code takes advantage of the [async/await syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) to make asynchronous code look cool, and in general follows the [Standard JS](http://standardjs.com/) style.

## File structure

![](https://raw.githubusercontent.com/wiki/alakajam-team/alakajam/images/layers-v2.png)

| Name | Description | See also |
| ------ | ------- | ------ |
| articles/ | List of articles to be displayed in the Docs section of the site. | |
| assets/ | Custom CSS and JavaScript. All the CSS will be built automatically into a single file thanks to [PostCSS](https://postcss.org/), same with the JS thanks to [Webpack](https://webpack.js.org/). We can use most of the latest CSS/JS features we want thanks to [CSSNext](http://cssnext.io/features/) and Babel respectively. | |
| **controllers/** | Implements the routes (see `index.js`) and the handling of requests, using [Express](http://expressjs.com/en/4x/api.html). Data is passed to/retrieved from services, then we eventually choose a template to render. |  |
| **core/** | Technical setup and various utilities central to the services, controllers & templates. |  |
| githook/ | Run the `install` script inside to make sure the code style is always validated before you commit code. | | 
| migration/ | Database migrations. | |
| **services/** | The bulk of the logic. Interacts with the database through [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder), exposing features to the controllers. |  |
| **static/** | Static assets (pictures, external libraries, etc.) |  |
| **templates/** | HTML templates. They are rendered from the controllers, and processed by [Nunjucks](https://mozilla.github.io/nunjucks/templating.html). |  |
| tests/ | A vague attempt at introducing unit tests. | |
| config.sample.js | An example configuration file. The one actually used by server upon launch is `config.js` (created automatically if it doesn't exist). | |
| server.js | The entry point of the application, initializing Express, PostCSS, Webpack etc. |  |
