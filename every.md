Checks if all values satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
set.every(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.every(x, v => v > 0);
// false

set.every(x, v => v > -10);
// true
```

### references

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[some]: https://github.com/nodef/extra-set/wiki/some
[every]: https://github.com/nodef/extra-set/wiki/every
[:running:]: https://npm.runkit.com/@extra-set/every
[:package:]: https://www.npmjs.com/package/@extra-set/every
[:moon:]: https://www.npmjs.com/package/@extra-set/every.min
[:ledger:]: https://unpkg.com/@extra-set/every/
[:vhs:]: https://asciinema.org/a/339316
