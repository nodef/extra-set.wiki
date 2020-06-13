Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
set.some(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.some(x, v => v > 10);
// false

map.some(x, v => v < 0);
// true
```

### references

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[:running:]: https://npm.runkit.com/@extra-map/some
[:package:]: https://www.npmjs.com/package/@extra-map/some
[:moon:]: https://www.npmjs.com/package/@extra-map/some.min
[:ledger:]: https://unpkg.com/@extra-map/some/
[some]: https://github.com/nodef/extra-map/wiki/some
[every]: https://github.com/nodef/extra-map/wiki/every
[:vhs:]: https://asciinema.org/a/339056
[:running:]: https://npm.runkit.com/@extra-set/some
[:package:]: https://www.npmjs.com/package/@extra-set/some
[:moon:]: https://www.npmjs.com/package/@extra-set/some.min
[:ledger:]: https://unpkg.com/@extra-set/some/
