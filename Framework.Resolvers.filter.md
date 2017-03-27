## dab.filter

### Description

`dab.filter(vals, f) -> {array|object}` filters the values in `val` that match
the truth test of `f(value, data, opts, callback)`. The `callback` has the
signature `(err, bool)`.
 
### Example

```javascript
function filterComment (val, data, opts, callback) {
  return callback (null, val.comment !== 'This is comment number 1');
}

function computeComment (user) {
  var i = user;

  return function __computeComment (data, opts, callback) {
    const user = data.get ('users.' + i + '._id');
    const comment = 'This is comment number ' + (this.index + 1);

    return callback (null, {user: user, comment: comment});
  }
}

var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // Generate 80 comments between users.0 and users.1, and filter
  // the comments with a specific message.
  comments: dab.filter (
      dab.concat (
        dab.times (30, computeComment (0)),
        dab.times (50, computeComment (1))
      ), filterComment)
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]