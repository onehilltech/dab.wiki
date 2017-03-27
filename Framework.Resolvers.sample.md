## dab.sample

### Description

`dab.sample(arr, n) -> []` randomly selects `n` values from `arr`. If you do not
provide a value for `n`, the a single random value is resolved. 
 
### Example

```javascript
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

  // generate 80 comments, and shuffle them
  comments: dab.shuffle (
      dab.concat (
        dab.times (30, computeComment (0)),
        dab.times (50, computeComment (1))))
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]