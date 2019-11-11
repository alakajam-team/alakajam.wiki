## Summary

Alakajam is a website powered by a [NodeJS](https://nodejs.org/api/documentation.html) server. If you have decent knowledge of modern JavaScript, you should be able to get started quickly. The main techs we use are:

* [TypeScript](https://www.typescriptlang.org/) (extension of the JavaScript language) *(\*)*
* [Express](http://expressjs.com/en/4x/api.html) (web framework)
* [Nunjucks](https://mozilla.github.io/nunjucks/templating.html) (server-side templates)
* [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder)
  * [TypeORM](https://typeorm.io/) (ORM) as an early, progressive replacement to Bookshelf
* [PostgreSQL](https://www.postgresql.org/) (database), although [SQLite](https://www.sqlite.org/index.html) is supported for development
* [Bootstrap 3](http://getbootstrap.com/components/)/[Bootflat](http://bootflat.github.io/documentation.html) (UI)
* [SASS](https://sass-lang.com/) ("extended" CSS)

The trickiest part of the sources is the [Bookshelf](http://bookshelfjs.org/) ORM: while it simplifies a lot how database queries are run, it can take some time to get used to.

> *(\*)* You may find that we're not taking advantage of TypeScript that much in practice, or inconsistently. That's because the project has been initially coded in JavaScript, then migrated. We aim to improve that little by little.

## File structure

> :warning: Wildly outdated since a June 2019 refactoring :warning:

![](https://raw.githubusercontent.com/wiki/alakajam-team/alakajam/images/layers-v4.png)

| Name | Description | See also |
| ------ | ------- | ------ |
| **client/** | Client TypeScript and SASS sources. All the SAAS will be built automatically into a CSS file, same with the TypeScript thanks to [Webpack](https://webpack.js.org/). Don't worry about browser support, [Babel](https://babeljs.io/) will figure things out. | [Working with client side JavaScript](Working-with-client-side-JavaScript) |
| cypress/ | Set of integration tests based on [Cypress](https://www.cypress.io/). We use [CircleCI](https://circleci.com/gh/alakajam-team/alakajam/tree/master) to run these (and unit tests) to detect regressions in the code automatically. Far from extensive, but can catch some regressions. | |
| deployment/ | Scripts & files used on the live server. | |
| githooks/ | Run the `install` script inside to make sure the code style is always validated before you commit code. | | 
| **server/** | The entire NodeJS server, handles all the web requests (see [Express](http://expressjs.com/en/4x/api.html)) processes them, interacts with the database (see [Bookshelf](http://bookshelfjs.org/) (ORM) + [Knex](http://knexjs.org/) (SQL builder)) and eventually renders a page through a template (see [Nunjucks](https://mozilla.github.io/nunjucks/templating.html)). You may find some unit tests in there, powered by ![Mocha](https://mochajs.org/) + ![Chai](https://www.chaijs.com/) + ![Sinon](https://sinonjs.org). | |
| **server/migrations** | All files put here will be processed by [Knex](http://knexjs.org/) on startup to upgrade the database tables. | |
| **static/** | Static assets (pictures, external libraries, etc.) |  |
| config.sample.js | An example configuration file. The one actually used by server upon launch is `config.js` (created automatically if it doesn't exist). | |