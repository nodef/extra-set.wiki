Creates a set from values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$].

<br>

```javascript
set.from(vs, [fm]);
// vs: values
// fm: map function (v, i, x)
```

```javascript
const set = require('extra-set');

var vs = [1, 2, 3, 4];
set.from(vs);
// Set(4) { 1, 2, 3, 4 }

set.from(vs, v => v % 2);
// Set(2) { 1, 0 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-set/wiki/from
[:running:]: https://npm.runkit.com/@extra-set/from
[:package:]: https://www.npmjs.com/package/@extra-set/from
[:moon:]: https://www.npmjs.com/package/@extra-set/from.min
[:ledger:]: https://unpkg.com/@extra-set/from/
[:vhs:]: https://asciinema.org/a/339326
[from$]: https://github.com/nodef/extra-set/wiki/from$
