## Services

Services are were the bulk of the logic happens. Fetching and sorting the comments of a blog post, computing the rankings for an event, eliminating a theme... Each of these tasks is simply exposed by a JavaScript function, and these functions are regrouped by topic in services. 

A simple example from the actual code: 

```javascript
// post-service.js

module.exports = {
  findCommentsByUser // (1)
}

async function findCommentsByUser (user) {  // (2)
  return models.Comment.where('user_id', user.get('id'))  // (3)
    .orderBy('created_at', 'DESC')
    .fetchAll({ withRelated: ['user', 'node'] })
}
```

1. Registers the function to expose, so that controllers (or other services) can call `postService.findCommentsByUser`
2. The actual definition. Most of our service functions start the `async` keyword, because they do asynchronous work like querying the database, or reading/writing a file. The most common way to use that function will be with the `await` keyword: `let comments = await findCommentsByUser(user)`.
3. The implementation here is a simple-ish database query, constructed with the [Bookshelf](https://bookshelfjs.org/) ORM. The API call will return a Promise for a list of comments (or in Bookshelf terms, a "collection" of comment "models"). If you know SQL, the only part that might puzzle you is the `withRelated` bit: Bookshelf allows us here to do joins on related tables, fetching all the data we need in a single API call. 

> ℹ️ If you're comfortable with Promises, you might notice that `findCommentsByUser` does not actually require the `async` keyword. We still like to use it to make Promise-returning functions recognizable at a glance.


## Models

The Bookshelf API masks a lot of non-exciting SQL stuff like:

* Joining tables ;
* Serialization/deserialization to the correct data types ;
* Managing timestamps (= marking the creation/update time of a table row) ;
* Properly cascading deletions.

All the magic is made possible by registering all the tables and their relations as Bookshelf "models", in the `core/models.js`.
