# Resolvers

Resolvers are functions that act as placeholders for a concrete
value, which is resolved during the build process. A resolver can 
produce a scalar, an array, or an object. It just depends the type of 
resolver.

All resolvers have the signature `f (data, opts, callback)`:

* `data`: Root of current data model with [object-path](https://github.com/mariocasciaro/object-path) interface
* `opts`: Options passed to `dab.build`
* `callback`: Function with signature `(err, value)`

## List of resolvers

* [[dab.computed|API.Resolvers.computed]]
* [[dab.concat|Framework.Resolvers.concat]]
* [[dab.get|Framework.Resolvers.get]]
* [[dab.filter|Framework.Resolvers.filter]]
* [[dab.map|Framework.Resolvers.map]]
* [[dab.ref|Framework.Resolvers.ref]]
* [[dab.times|Framework.Resolvers.times]]
* [[dab.sample|Framework.Resolvers.sample]]
* [[dab.shuffle|Framework.Resolvers.shuffle]]

