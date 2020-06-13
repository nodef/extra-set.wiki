Gives values present in both sets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [intersection], [intersection$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
set.intersection(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
var y = new Set([2, 3, 5]);
set.intersection(x, y);
// Set(2) { 2, 3 }
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)


[:package:]: https://www.npmjs.com/package/@extra-map/intersection
[:moon:]: https://www.npmjs.com/package/@extra-map/intersection.min
[:ledger:]: https://unpkg.com/@extra-map/intersection/
[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[intersection$]: https://github.com/nodef/extra-map/wiki/intersection$
[:vhs:]: https://asciinema.org/a/339017

[:package:]: https://www.npmjs.com/package/@extra-set/intersection
[:moon:]: https://www.npmjs.com/package/@extra-set/intersection.min
[:ledger:]: https://unpkg.com/@extra-set/intersection/
[:running:]: https://npm.runkit.com/@extra-set/intersection
