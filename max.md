Finds largest entry.
[:package:](https://www.npmjs.com/package/@extra-set/max)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/max)
[:vhs:](https://asciinema.org/a/339339)
[:moon:](https://www.npmjs.com/package/@extra-set/max.min)
[:scroll:](https://unpkg.com/@extra-set/max/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
set.max(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
// → [value, value]
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.max(x);
// [ 2, 2 ]

set.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ -4, -4 ]

set.max(x, null, v => Math.abs(v));
// [ -4, -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[min]: https://github.com/nodef/extra-set/wiki/min
[max]: https://github.com/nodef/extra-set/wiki/max
[range]: https://github.com/nodef/extra-set/wiki/range
