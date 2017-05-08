# Techs

This [NodeJS](https://nodejs.org/api/documentation.html) app is based on [Express](http://expressjs.com/en/4x/api.html), [Nunjucks](https://mozilla.github.io/nunjucks/templating.html) (server-side templates), and the full [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder) combo on top of a relational database (tested with SQLite & PostgreSQL). There's also [Winston](https://github.com/winstonjs/winston) for logging and [JSDoc](http://usejsdoc.org/) for documentation. The website is mostly static, so things are kept simple on the client-side, just [Bootstrap](http://getbootstrap.com/components/) (in [Bootflat](http://bootflat.github.io/documentation.html) flavour) and CSS enhanced by [CSSNext](http://cssnext.io/features/) (no build chain for now, the CSS is compiled live).

The code takes advantage of the [async/await syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function) to make asynchronous code look cool, and in general follows the [Standard JS](http://standardjs.com/) style.

# Sources documentation

[JSDoc is available here](https://mkalam-alami.github.io/wejam/) (still early and incomplete)

# Architecture layers

[[images/layers-v2.png]]

# Database model

Here's the general plan for the database model (subject to change!):

[[images/model.png]]
