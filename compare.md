Compares two sets.

```javascript
set.compare(x, y);
// x: a set
// y: another set
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const set = require('extra-set');

set.compare(new Set([1, 2]), new Set([1, 2]));
// 0

set.compare(new Set([1, 2]), new Set([1, 2, 3]));
// 1
```

### references

- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[lists]: https://javascript.info/iterable
