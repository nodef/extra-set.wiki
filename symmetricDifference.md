Gives a set with values in odd number of [collections].

```javascript
set.symmetricDifference(...cs);
// cs: collections
```

```javascript
const set = require('extra-set');

set.symmetricDifference([1, 2, 3], [2, 3, 4]);
// Set(2) { 1, 4 }

set.symmetricDifference([1, 2, 3], [2, 3, 4], [3, 4, 5]);
// Set(3) { 1, 3, 5 }

set.symmetricDifference([1, 2], [3, 4]);
// Set(4) { 1, 2, 3, 4 }
```

### references

- [Applying the symmetric difference to multiple sets](https://math.stackexchange.com/questions/174584/applying-the-symmetric-difference-to-multiple-sets)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[collections]: https://javascript.info/iterable