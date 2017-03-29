## dab.times

### Description

`dab.times(n, f) -> []` executes the function `f(i, opts, callback)` `n` times. The resolved value 
is an array. The context of `f` is the current data model.
 
### Example

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  organizations: dab.times (5, function (i, opts, callback) {
    const orgName = 'Organization ' + i;
    var org = {name: orgName, owner: dab.ref ('users.0')};

    return callback (null, org);
  })  
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]