## dab.computed

### Description

`dab.computed(f)` computes an context-specific value using the provided 
function `f -> value|Promise`. 

`f` has the context of the current resolver.

### Example

```javascript
function randomInt () {
  return Math.floor (Math.random () * (60 - 18)) + 18;
}

var data: {
  users: [
    { first_name: 'John', last_name: 'Doe', age: dab.computed (randomInt) }
  ]
}
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]
