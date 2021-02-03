Gives values not present in both sets.
[:package:](https://www.npmjs.com/package/@extra-set/symmetric-difference-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/symmetric-difference-update)
[:vhs:](https://asciinema.org/a/340259)
[:moon:](https://www.npmjs.com/package/@extra-set/symmetric-difference-update.min)
[:scroll:](https://unpkg.com/@extra-set/symmetric-difference-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [symmetricDifference], [symmetricDifference$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
set.symmetricDifference$(x, y);
// x: a set (updated)
// y: another set
// → x
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
var y = new Set([3, 4, 5, 6]);
set.symmetricDifference$(x, y);
// Set(4) { 1, 2, 5, 6 }

x;
// Set(4) { 1, 2, 5, 6 }

var x = new Set([1, 2, 3, 4]);
var y = new Set([4, 5, 6]);
set.symmetricDifference$(x, y);
// Set(5) { 1, 2, 3, 5, 6 }
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)
- [Applying the symmetric difference to multiple sets](https://math.stackexchange.com/questions/174584/applying-the-symmetric-difference-to-multiple-sets)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[union]: https://github.com/nodef/extra-set/wiki/union
[intersection]: https://github.com/nodef/extra-set/wiki/intersection
[difference]: https://github.com/nodef/extra-set/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-set/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-set/wiki/isDisjoint
[symmetricDifference$]: https://github.com/nodef/extra-set/wiki/symmetricDifference$
