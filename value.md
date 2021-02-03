Picks an arbitrary value.
[:package:](https://www.npmjs.com/package/@extra-set/value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/value)
[:vhs:](https://asciinema.org/a/339366)
[:moon:](https://www.npmjs.com/package/@extra-set/value.min)
[:scroll:](https://unpkg.com/@extra-set/value/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [value], [values], [isValue].

<br>

```javascript
set.value(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.value(x);
// 3

set.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[value]: https://github.com/nodef/extra-set/wiki/value
[values]: https://github.com/nodef/extra-set/wiki/values
[isValue]: https://github.com/nodef/extra-set/wiki/isValue
