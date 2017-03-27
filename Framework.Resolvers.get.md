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

  backup: dab.get ('users')
};
```

[[Back to resolvers|Framework.Resolvers#list-of-resolvers]]