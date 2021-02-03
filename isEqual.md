Checks if two sets are equal.
[:package:](https://www.npmjs.com/package/@extra-set/is-equal)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/is-equal)
[:vhs:](https://asciinema.org/a/339333)
[:moon:](https://www.npmjs.com/package/@extra-set/is-equal.min)
[:scroll:](https://unpkg.com/@extra-set/is-equal/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [compare], [isEqual].

<br>

```javascript
set.isEqual(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2]);
var y = new Set([1, 2]);
set.isEqual(x, y);
// true

var y = new Set([11, 12]);
set.isEqual(x, y);
// false
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[compare]: https://github.com/nodef/extra-set/wiki/compare
[isEqual]: https://github.com/nodef/extra-set/wiki/isEqual
