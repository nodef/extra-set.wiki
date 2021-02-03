Gets set without the first value.
[:package:](https://www.npmjs.com/package/@extra-set/tail)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/tail)
[:vhs:](https://asciinema.org/a/339361)
[:moon:](https://www.npmjs.com/package/@extra-set/tail.min)
[:scroll:](https://unpkg.com/@extra-set/tail/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [head], [tail].

<br>

```javascript
set.tail(x);
// x: a set
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3]);
set.tail(x);
// Set(2) { 2, 3 }

var x = new Set([1]);
set.tail(x);
// Set(0) {}
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-set/wiki/head
[tail]: https://github.com/nodef/extra-set/wiki/tail
