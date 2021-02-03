Checks if sets have no common values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
set.isDisjoint(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
var y = new Set([3, 4]);
set.isDisjoint(x, y);
// false

var y = new Set([4]);
set.isDisjoint(x, y);
// true
```

<br>
<br>


## References

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[union]: https://github.com/nodef/extra-set/wiki/union
[intersection]: https://github.com/nodef/extra-set/wiki/intersection
[difference]: https://github.com/nodef/extra-set/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-set/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-set/wiki/isDisjoint
[:running:]: https://npm.runkit.com/@extra-set/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-set/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-set/is-disjoint.min
[:ledger:]: https://unpkg.com/@extra-set/is-disjoint/
[:vhs:]: https://asciinema.org/a/339331
