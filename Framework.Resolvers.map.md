## dab.map

### Description

`dab.map(values, f) -> *` maps the values in `values` using the provided
function `f(value, data, opts, callback)`. The `callback` has the
signature `(err, value)`. If `values` is a hash, then the context of `f` 
is the current hash.

### Example

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // convert first_name and last_name to lowercase
  mapped: dab.map (
    dab.get ('users'), 
    function (item, data, opts, callback) {
      var ret = {
        first_name: item.first_name.toLowerCase (), 
        last_name: item.last_name.toLowerCase ()
      };

      return callback (null, ret);
    })
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]