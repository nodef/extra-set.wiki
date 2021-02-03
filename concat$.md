Appends values from sets.
[:package:](https://www.npmjs.com/package/@extra-set/concat-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/concat-update)
[:vhs:](https://asciinema.org/a/339304)
[:moon:](https://www.npmjs.com/package/@extra-set/concat-update.min)
[:scroll:](https://unpkg.com/@extra-set/concat-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [concat], [concat$].

<br>

```javascript
set.concat$(x, ...ys);
// x:  a set (updated)
// ys: other sets
// → x
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2]);
var y = new Set([3, 4]);
set.concat$(x, y);
// Set(4) { 1, 2, 3, 4 }

x;
// Set(4) { 1, 2, 3, 4 }

var x = new Set([1, 2]);
var z = new Set([40, 50]);
set.concat$(x, y, z);
// Set(6) { 1, 2, 3, 4, 40, 50 }
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[concat]: https://github.com/nodef/extra-set/wiki/concat
[concat$]: https://github.com/nodef/extra-set/wiki/concat$
