Gives values present in both sets.
[:package:](https://www.npmjs.com/package/@extra-set/intersection)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/intersection)
[:vhs:](https://asciinema.org/a/339329)
[:moon:](https://www.npmjs.com/package/@extra-set/intersection.min)
[:scroll:](https://unpkg.com/@extra-set/intersection/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [intersection], [intersection$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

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

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[intersection]: https://github.com/nodef/extra-set/wiki/intersection
[intersection$]: https://github.com/nodef/extra-set/wiki/intersection$
[union]: https://github.com/nodef/extra-set/wiki/union
[difference]: https://github.com/nodef/extra-set/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-set/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-set/wiki/isDisjoint
