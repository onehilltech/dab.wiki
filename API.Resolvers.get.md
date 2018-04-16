## dab.get

### Description

`dab.get(path) -> value` get a value at `path` from the current data model. 
 
### Example

```javascript
var data = {
  users: [
    {first_name: 'John', last_name: 'Doe'},
    {first_name: 'Jane', last_name: 'Doe'}
  ],

  backups: [
    dab.get ('users')
  ]
};
```

[[Back to resolvers|API.Resolvers#list-of-resolvers]]