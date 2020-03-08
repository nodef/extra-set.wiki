Checks if [collections] have no value in common.

```javascript
set.isDisjoint(s, ...cs);
// s:  a set
// cs: collections
```

```javascript
const set = require('extra-set');

var s = new Set([2, 3]);
set.isDisjoint(s, [4, 5]);
// true

set.isDisjoint(s, [4, 5], [1]);
// true

set.isDisjoint(s, [2, 5]);
// false
```

### references

- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[collections]: https://javascript.info/iterable