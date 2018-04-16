## dab.map

### Description

`dab.map(values, f) -> *` maps the values in `values` using the provided
function `f`. The function `f` is expected to have the signature 
`f(value, index|key) -> value` depending on `values` being an array or a plain
object.

The context of `f` is the current resolver.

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

[[Back to resolvers|API.Resolvers#list-of-resolvers]]