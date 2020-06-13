Combines entries from maps. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [cartesianProduct], [zip].

```javascript
map.zip(xs, [fm], [ft], [vd]);
// xs: maps
// fm: map function (vs, k, null)
// ft: till function (dones) (some)
// vd: default value
```

```javascript
const set = require('extra-set');
const array = require('extra-array');

var x = new Set([1, 2, 3]);
var y = new Set([10, 20]);
set.zip([x, y]);
// set(2) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ] } (shortest)

set.zip([x, y], ([a, b]) => a + b);
// set(2) { 'a' => 11, 'b' => 22 }

set.zip([x, y], null, array.some);
// set(2) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ] } (shortest)

set.zip([x, y], null, array.every, 0);
// set(3) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ], 'c' => [ 3, 0 ] } (longest)

set.zip([x, y], null, array.head, 0);
// set(3) { 'a' => [ 1, 10 ], 'b' => [ 2, 20 ], 'c' => [ 3, 0 ] } (first)
```

### references

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip: lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip: sugarjs](https://sugarjs.com/docs/#/Array/zip)
