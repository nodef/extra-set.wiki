Creates set from iterable.
[:package:](https://www.npmjs.com/package/@extra-set/from-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/from-update)
[:vhs:](https://asciinema.org/a/340254)
[:moon:](https://www.npmjs.com/package/@extra-set/from-update.min)
[:scroll:](https://unpkg.com/@extra-set/from-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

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
[from$]: https://github.com/nodef/extra-set/wiki/from$
