# Resolvers

Resolvers are functions that act as placeholders for a concrete
value, which is resolved during the build process. A resolver can 
produce a scalar, an array, or an object. It just depends the type of 
resolver.

All resolvers have the signature `f (data, opts, callback)`:

* `data`: Root of current data model with [object-path](https://github.com/mariocasciaro/object-path) interface
* `opts`: Options passed to `dab.build`
* `callback`: Function with signature `(err, value)`

Lastly, if the resolver is the value of a hash, the context of the resolver
is the current hash. This allows you to access the current values of the hash
via `this` in the resolver function.

## List of Resolvers

* [dab.computed](#dabcomputed)
* [dab.ref](#dabref)
* [dab.times](#dabtimes)

### dab.computed

`dab.computed(f)` computes a value using the provided function `f`. `f` inherits
the context of `dab.computed`.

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

### dab.ref

`dab.ref(path)` resolves the `_id` of the model at `path`. 

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],
  
  friendships: [
    {user1: dab.ref ('users.0'), user2: dab.ref ('users.1')}
  ]
};
```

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