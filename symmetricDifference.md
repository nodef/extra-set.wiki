Gives values not present in both sets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
set.symmetricDifference(x, y);
// x: a set
// y: another set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['c', 30], ['d', 40], ['e', 50], ['f', 60]]);
map.symmetricDifference(x, y);
// Map(4) { 'a' => 1, 'b' => 2, 'e' => 50, 'f' => 60 }

var y = new Map([['d', 40], ['e', 50], ['f', 60]]);
map.symmetricDifference(x, y);
// Map(5) { 'a' => 1, 'b' => 2, 'c' => 3, 'e' => 50, 'f' => 60 }
```

### references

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

[:running:]: https://npm.runkit.com/@extra-map/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-map/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-map/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-map/symmetric-difference/
[union]: https://github.com/nodef/extra-map/wiki/union
[intersection]: https://github.com/nodef/extra-map/wiki/intersection
[difference]: https://github.com/nodef/extra-map/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-map/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-map/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/339061
[:running:]: https://npm.runkit.com/@extra-set/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-set/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-set/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-set/symmetric-difference/
