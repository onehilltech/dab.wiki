## dab.computed

### Description

`dab.computed(f)` computes a value using the provided function `f`. `f` inherits
the context of `dab.computed`.

### Example

```javascript
function randomInt (opts, callback) {
  var age = Math.floor (Math.random () * (60 - 18)) + 18;
  return callback (null, age);
}

var data: {
  users: [
    { first_name: 'John', last_name: 'Doe', age: age: dab.computed (computeAge) }
  ]
}
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]
