## dab.get

### Description

`dab.get(path) -> value` get a value at `path` from the current data model. 

The `path` can have nested parts. For example, `'users[10]'` will get the model at
index `10` in the `users` collection. Likewise, `'users[10].first_name'` will get the
`first_name` property of the model at index `10` in the `users` collection.
 
### Example

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  backups: dab.get ('users')
};
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]