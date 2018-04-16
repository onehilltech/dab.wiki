## dab.map

### Description

`dab.map(values, f) -> *` maps the items in `values` using the provided
function `f`. The function `f` is expected to have the signature 
`f(item, index|key) -> value|Promise` depending on `values` being an array or a plain
object.

The context of `f` is the current resolver.

### Example

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // create a profile for each user
  profiles: dab.map (
    dab.get ('users'), 
    function (user, i) {
      return {_id: user._id, show_unread_messages: false};
    })
};
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]