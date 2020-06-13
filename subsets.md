Lists all possible subsets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
set.subsets(x, [n]);
// x: a set
// n: number of values (-1 => any)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'a' => 1 },
//   Map(1) { 'b' => 2 },
//   Map(2) { 'a' => 1, 'b' => 2 }
// ]

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
[...map.submaps(x)];
// [
//   Map(0) {},
//   Map(1) { 'a' => 1 },
//   Map(1) { 'b' => 2 },
//   Map(2) { 'a' => 1, 'b' => 2 },
//   Map(1) { 'c' => 3 },
//   Map(2) { 'a' => 1, 'c' => 3 },
//   Map(2) { 'b' => 2, 'c' => 3 },
//   Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[:running:]: https://npm.runkit.com/@extra-map/subobjects
[:package:]: https://www.npmjs.com/package/@extra-map/subobjects
[:moon:]: https://www.npmjs.com/package/@extra-map/subobjects.min
[:ledger:]: https://unpkg.com/@extra-map/subobjects/
[subobject]: https://github.com/nodef/extra-map/wiki/subobject
[subobjects]: https://github.com/nodef/extra-map/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-map/wiki/isSubobject
[:running:]: https://npm.runkit.com/@extra-map/submaps
[:package:]: https://www.npmjs.com/package/@extra-map/submaps
[:moon:]: https://www.npmjs.com/package/@extra-map/submaps.min
[:ledger:]: https://unpkg.com/@extra-map/submaps/
[:vhs:]: https://asciinema.org/a/339058
[:running:]: https://npm.runkit.com/@extra-set/subsets
[:package:]: https://www.npmjs.com/package/@extra-set/subsets
[:moon:]: https://www.npmjs.com/package/@extra-set/subsets.min
[:ledger:]: https://unpkg.com/@extra-set/subsets/
