# Data Management

* [dab.build](#dabbuild)
* [dab.clear](#dabclear)
* [dab.seed](#dabseed)

## dab.build

`dab.build (data, [opts])` builds a data model from the `data` model 
specification.

* `data`: The data specification to build
* `opts`: Optional build options
  * `id`: Id key for each model, default is `_id` 

The result of `dab.build` is a hash of collections. Each element in the 
collection is a [mongoose](http://mongoosejs.com/) model.

### Example

The following example will generate 100 users, and 100,000 comments. Each
comment will randomly select a user as the commenter.

```javascript
var data = {
  users: dab.times (100, function (i) {
    return {name: `User ${i}`};
  }),

  comments: dab.times (100000, function (i) {
    return {
      user: dab.ref (dab.sample (dab.get ('users'))) 
      comment: `This is comment ${i}`
    };
  });
};

dab.build (data).then (data => {
  // data is the generated data
});
```

## dab.clear

`dab.clear (conn, models = [])` clears the data on connection. 

* `conn`: Target connection to clear the data. If `conn` is omitted, then the 
default connection is used. 
* `models`: An optional array that explicitly states what models (or collections) 
to clear. If `models` is omitted, then all models (or collections) on `conn` are
cleared from the database.

### Example

This example will clear the data from the `users` table on the default
database connection.

```javascript
dab.clear (mongoose, ['user']).then (() => {

});
```
## dab.seed

`dab.seed (conn, data)` seeds the database with the current collection of 
[mongoose](http://mongoosejs.com/) documents. Each key in the hash corresponds to 
the plural name of the model registered with the mongoose connection. For example, 
the key `users` implies mongoose has a model named `user`. 

The result of `dab.seed` is a hash where each entry is a collection of mongoose models.

### Example

The following code will seed the default connection.

```javascript
dab.build (data).then (models => {
  return dab.seed (mongoose, models)
}).then (models => {
  // the mongoose models
});
```
