## dab.computed

### Description

`dab.computed(f)` computes a value using the provided function `f`. `f` inherits
the context of `dab.computed`.

### Example

```javascript
function computeEmail (data, opts, callback) {
  var email = this.first_name.toLowerCase () + '.' + 
    this.last_name.toLowerCase () + '@no-reply.com';

  return callback (null, email)
}

var data: {
  users: [
    {
     first_name: 'John', 
     last_name: 'Doe', 
     email: dab.computed (computeEmail)
  ]
}
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]
