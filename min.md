Finds smallest entry.
[:package:](https://www.npmjs.com/package/@extra-set/min)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/min)
[:vhs:](https://asciinema.org/a/339340)
[:moon:](https://www.npmjs.com/package/@extra-set/min.min)
[:scroll:](https://unpkg.com/@extra-set/min/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
set.min(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
// → [value, value]
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, -3, -4]);
set.min(x);
// [ -4, -4 ]

set.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, 1 ]

set.min(x, null, v => Math.abs(v));
// [ 1, 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[min]: https://github.com/nodef/extra-set/wiki/min
[max]: https://github.com/nodef/extra-set/wiki/max
[range]: https://github.com/nodef/extra-set/wiki/range
