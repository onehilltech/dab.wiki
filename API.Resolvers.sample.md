## dab.sample

### Description

`dab.sample(arr, [n]) -> []` randomly selects `n` values from `arr`. 

* `arr`: Array of elements
* `n`: Number of elements to randomly select; if `n=1`, then select a single element 
 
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

[[Back to resolvers|API.Resolvers#list-of-resolvers]]