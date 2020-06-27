Creates a set from values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [from$].

```javascript
set.from(vs, [fm]);
// vs: values
// fm: map function (v, i, x)
```

```javascript
const set = require('extra-set');

var vs = [1, 2, 3];
set.from(vs);
// Set(3) { 1, 2, 3 }
```

### references

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-set/wiki/from
[:running:]: https://npm.runkit.com/@extra-set/from
[:package:]: https://www.npmjs.com/package/@extra-set/from
[:moon:]: https://www.npmjs.com/package/@extra-set/from.min
[:ledger:]: https://unpkg.com/@extra-set/from/
[:vhs:]: https://asciinema.org/a/339326
[from$]: https://github.com/nodef/extra-set/wiki/from$
