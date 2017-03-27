## dab.ref

### Description

`dab.ref(path)` resolves the `_id` of the model at `path`. 

### Examples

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

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]