Checks if sets have no common values.
[:package:](https://www.npmjs.com/package/@extra-set/is-disjoint)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/is-disjoint)
[:vhs:](https://asciinema.org/a/339331)
[:moon:](https://www.npmjs.com/package/@extra-set/is-disjoint.min)
[:scroll:](https://unpkg.com/@extra-set/is-disjoint/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
set.isDisjoint(x, y);
// x: a set
// y: another set
```

```javascript
const set = require("extra-set");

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
