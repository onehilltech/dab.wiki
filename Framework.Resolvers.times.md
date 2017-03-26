### dab.times

`dab.times(n, f) -> []` executes the function `f` `n` times. The resolved value 
is an array. The context of function `f` is extended with

* `index`: The current index, or iteration
 
```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  organizations: dab.times (5, function (data, opts, callback) {
    return callback (null, {name: 'Organization' + this.index, owner: dab.ref ('users.0')});
  })  
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]