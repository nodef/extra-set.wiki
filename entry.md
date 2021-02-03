Picks an arbitrary entry.
[:package:](https://www.npmjs.com/package/@extra-set/entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/entry)
[:vhs:](https://asciinema.org/a/339314)
[:moon:](https://www.npmjs.com/package/@extra-set/entry.min)
[:scroll:](https://unpkg.com/@extra-set/entry/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [entry], [entries], [isEntry].

<br>

```javascript
set.entry(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3]);
set.entry(x);
// [ 3, 3 ]

set.entry(x, 0.5);
// [ 2, 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[entry]: https://github.com/nodef/extra-set/wiki/entry
[entries]: https://github.com/nodef/extra-set/wiki/entries
[isEntry]: https://github.com/nodef/extra-set/wiki/isEntry
