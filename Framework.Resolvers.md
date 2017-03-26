# Resolvers

Resolvers are functions that act as placeholders for the concrete
value, which is resolved during the build process. A resolver can 
product a scalar value, an array, or an object. It just depends 
the type of resolver.

## List of Resolvers

* [dab.computed](#dabcomputed)
* [dab.ref](#dabref)

### dab.computed

`dab.computed (f)` computes a value using the provided function. The context
of the function `f` depends on the location of the resolver. If the resolver
is the value of a hash, then the context of 

```javascript
function computeEmail (data, opts, callback) {
  var email = this.first_name.toLowerCase () + '.' + this.last_name.toLowerCase () + '@no-reply.com';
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

### dab.ref


