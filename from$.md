Creates set from iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromLists].

```javascript
set.from$(vs);
// vs: iterable (updatable if set)
```

```javascript
const set = require('extra-set');

var vs = [1, 2, 3];
set.from$(vs);
// Set(3) { 1, 2, 3 }

var x = new Set([1, 2, 3]);
var a = set.from$(x);
// Set(3) { 1, 2, 3 } (=== x)

a.delete(3);
x;
// Set(2) { 1, 2 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[from]: https://github.com/nodef/extra-set/wiki/from
[fromLists]: https://github.com/nodef/extra-set/wiki/fromLists
[:running:]: https://npm.runkit.com/@extra-set/from
[:package:]: https://www.npmjs.com/package/@extra-set/from
[:moon:]: https://www.npmjs.com/package/@extra-set/from.min
[:ledger:]: https://unpkg.com/@extra-set/from/
[:running:]: https://npm.runkit.com/@extra-set/from-update
[:vhs:]: https://asciinema.org/a/340254
[:package:]: https://www.npmjs.com/package/@extra-set/from-update
[:moon:]: https://www.npmjs.com/package/@extra-set/from-update.min
[:ledger:]: https://unpkg.com/@extra-set/from-update/
