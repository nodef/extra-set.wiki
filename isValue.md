Checks if set has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [isValue].

```javascript
set.isValue(x, v);
// x: a set
// v: value?
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.isValue(x, 3);
// true

set.isValue(x, 4);
// false
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[value]: https://github.com/nodef/extra-set/wiki/value
[values]: https://github.com/nodef/extra-set/wiki/values
[isValue]: https://github.com/nodef/extra-set/wiki/isValue
[:running:]: https://npm.runkit.com/@extra-set/is-value
[:package:]: https://www.npmjs.com/package/@extra-set/is-value
[:moon:]: https://www.npmjs.com/package/@extra-set/is-value.min
[:ledger:]: https://unpkg.com/@extra-set/is-value/
[:vhs:]: https://asciinema.org/a/339335
