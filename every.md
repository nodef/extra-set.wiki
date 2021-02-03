Checks if all values satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-set/every)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/every)
[:vhs:](https://asciinema.org/a/339316)
[:moon:](https://www.npmjs.com/package/@extra-set/every.min)
[:scroll:](https://unpkg.com/@extra-set/every/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [some], [every].

<br>

```javascript
set.every(x, [ft]);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.every(x, v => v > 0);
// false

set.every(x, v => v > -10);
// true
```

<br>
<br>


## References

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[some]: https://github.com/nodef/extra-set/wiki/some
[every]: https://github.com/nodef/extra-set/wiki/every
