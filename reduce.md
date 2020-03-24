Simplifies a set to a value.

```javascript
set.reduce(x, fn, [acc]);
// x:   a set
// fn:  reduce function (acc, v, v, x)
// acc: inital value
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.reduce(x, (acc, v) => acc + v);
// 10

set.reduce(x, (acc, v) => acc + v, 5);
// 15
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
