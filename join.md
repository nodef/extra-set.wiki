Joins values together.
[:package:](https://www.npmjs.com/package/@extra-set/join)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/join)
[:vhs:](https://asciinema.org/a/340256)
[:moon:](https://www.npmjs.com/package/@extra-set/join.min)
[:scroll:](https://unpkg.com/@extra-set/join/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

<br>

```javascript
set.join(x, [sep]);
// x:   a set
// sep: separator (,)
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3]);
set.join(x);
// "1,2,3"

set.join(x, ", ");
// "1, 2, 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
