Gets first value.
[:package:](https://www.npmjs.com/package/@extra-set/head)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/head)
[:vhs:](https://asciinema.org/a/340255)
[:moon:](https://www.npmjs.com/package/@extra-set/head.min)
[:scroll:](https://unpkg.com/@extra-set/head/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [head], [tail].

<br>

```javascript
set.head(x, [vd]);
// x:  a set
// vd: default value
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3]);
set.head(x);
// 1

var x = new Set();
set.head(x, -1);
// -1
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[head]: https://github.com/nodef/extra-set/wiki/head
[tail]: https://github.com/nodef/extra-set/wiki/tail
