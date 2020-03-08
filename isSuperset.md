Checks if all [collections] are part of set.

```javascript
set.isSuperset(s, ...cs);
// s:  a set
// cs: collections
```

```javascript
const set = require('extra-set');

var s = new Set([1, 2, 3, 4]);
set.isSuperset(s, [1, 2, 3]);
// true

set.isSuperset(s, [1, 2, 3], [2, 3, 4]);
// true

set.isSuperset(s, [1, 2, 3], [2, 5]);
// false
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