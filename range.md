Finds smallest and largest entries.
[:package:](https://www.npmjs.com/package/@extra-set/range)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/range)
[:vhs:](https://asciinema.org/a/339343)
[:moon:](https://www.npmjs.com/package/@extra-set/range.min)
[:scroll:](https://unpkg.com/@extra-set/range/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
set.range(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
// → [smallest, largest]
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, -3, -4]);
set.range(x);
// [ [ -4, -4 ], [ 2, 2 ] ]

set.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 1, 1 ], [ -4, -4 ] ]

set.range(x, null, v => Math.abs(v));
// [ [ 1, 1 ], [ -4, -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[min]: https://github.com/nodef/extra-set/wiki/min
[max]: https://github.com/nodef/extra-set/wiki/max
[range]: https://github.com/nodef/extra-set/wiki/range
