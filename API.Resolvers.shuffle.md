## dab.shuffle

### Description

`dab.shuffle(arr) -> []` shuffles the values in an array. 
 
### Example

```javascript
function computeComment (i, opts, callback) {
  const user = dab.ref (dab.sample (data.get ('users');
  const comment = 'This is comment number ' + (i + 1);

  return callback (null, {user: user, comment: comment});
}

var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // generate 80 comments, and shuffle them
  comments: dab.shuffle (dab.times (80, computeComment))
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]