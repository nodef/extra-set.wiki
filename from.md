Creates a set from values.
[:package:](https://www.npmjs.com/package/@extra-set/from)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/from)
[:vhs:](https://asciinema.org/a/339326)
[:moon:](https://www.npmjs.com/package/@extra-set/from.min)
[:scroll:](https://unpkg.com/@extra-set/from/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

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
[from$]: https://github.com/nodef/extra-set/wiki/from$
