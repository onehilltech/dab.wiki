## dab.sample

### Description

`dab.sample(arr, n) -> []` randomly selects `n` values from `arr`. If you do not
provide a value for `n`, the a random element from `arr` is returned. 
 
### Example

```javascript
function computeComment (user) {
  var u = user;

  return function __computeComment (i, opts, callback) {
    const user = data.get ('users.' + u + '._id');
    const comment = 'This is comment number ' + (i + 1);

    return callback (null, {user: user, comment: comment});
  }
}

var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // randomly sample 50 comments
  comments: dab.sample (
      dab.concat (
        dab.times (30, computeComment (0)),
        dab.times (50, computeComment (1))), 
      50)
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]