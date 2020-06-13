Lists cartesian product of sets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [cartesianProduct], [zip].

```javascript
set.cartesianProduct(xs, fn);
// xs: sets
// fn: map function (v)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
var y = new Set([10, 20]);
[...set.cartesianProduct([x, y])];
// [
//   Set(2) { 1, 10 },
//   Set(2) { 1, 20 },
//   Set(2) { 2, 10 },
//   Set(2) { 2, 20 },
//   Set(2) { 3, 10 },
//   Set(2) { 3, 20 }
// ]

[...set.cartesianProduct([x, y], a => set.max(a)[1])];
// [ 10, 20, 10, 20, 10, 20 ]
```

### references

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)
[cartesianProduct]: https://github.com/nodef/extra-set/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-set/wiki/zip
[:running:]: https://npm.runkit.com/@extra-set/cartesian-product
[:vhs:]: https://asciinema.org/a/339228
[:package:]: https://www.npmjs.com/package/@extra-set/cartesian-product
[:moon:]: https://www.npmjs.com/package/@extra-set/cartesian-product.min
[:ledger:]: https://unpkg.com/@extra-set/cartesian-product/
