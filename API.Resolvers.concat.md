## dab.concat

### Description

`dab.concat(...arrays) -> []` concatenates a list of arrays into a single array.
 
### Example

```javascript
function computeComment (user) {
  return function __computeComment (i) {
    const user = dab.ref (`users.${user}`);
    const comment = `This is comment number ${i + 1}`;

    return {user, comment};
  }
}

var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  // Generate 80 comments between users.0 and users.1
  comments: dab.concat (
    dab.times (30, computeComment (0)),
    dab.times (50, computeComment (1))
  )
};
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]