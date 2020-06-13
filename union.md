Gives values present in any set. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [union], [union$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
set.union(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
var y = new set([2, 3, 4]);
set.union(x, y);
// set(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 40 }
```

### references

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[:running:]: https://npm.runkit.com/@extra-map/union
[:package:]: https://www.npmjs.com/package/@extra-map/union
[:moon:]: https://www.npmjs.com/package/@extra-map/union.min
[:ledger:]: https://unpkg.com/@extra-map/union/
[union]: https://github.com/nodef/extra-map/wiki/union
[union$]: https://github.com/nodef/extra-map/wiki/union$
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/339066
[:running:]: https://npm.runkit.com/@extra-set/union
[:package:]: https://www.npmjs.com/package/@extra-set/union
[:moon:]: https://www.npmjs.com/package/@extra-set/union.min
[:ledger:]: https://unpkg.com/@extra-set/union/
