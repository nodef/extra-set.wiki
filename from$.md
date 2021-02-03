Creates set from iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$].

<br>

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

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-set/wiki/from
[:running:]: https://npm.runkit.com/@extra-set/from-update
[:vhs:]: https://asciinema.org/a/340254
[:package:]: https://www.npmjs.com/package/@extra-set/from-update
[:moon:]: https://www.npmjs.com/package/@extra-set/from-update.min
[:ledger:]: https://unpkg.com/@extra-set/from-update/
[from$]: https://github.com/nodef/extra-set/wiki/from$
