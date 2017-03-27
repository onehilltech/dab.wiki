# API

## dab.build

`dab.build` build a data model from the data model specification. The result
of `dab.build` is a hash of collections. Each element in the collection is a
[mongoose](http://mongoosejs.com/) model.

## dab.seed

`dab.seed` seeds the database with the current collection of [mongoose](http://mongoosejs.com/) 
documents.

## dab.clearData