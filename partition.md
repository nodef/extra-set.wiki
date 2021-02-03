Segregates values by test result.
[:package:](https://www.npmjs.com/package/@extra-set/partition)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/partition)
[:vhs:](https://asciinema.org/a/339341)
[:moon:](https://www.npmjs.com/package/@extra-set/partition.min)
[:scroll:](https://unpkg.com/@extra-set/partition/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [partition], [partitionAs].

<br>

```javascript
set.partition(x, ft);
// x:  a set
// ft: test function (v, v, x)
// → [satisfies, doesnt]
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.partition(x, v => v % 2 == 0);
// [ Set(2) { 2, 4 }, Set(2) { 1, 3 } ]

var x = new Set([1, 2, 3, 4, 5]);
set.partition(x, v => v % 2 == 1);
// [ Set(3) { 1, 3, 5 }, Set(2) { 2, 4 } ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-set/wiki/partition
[partitionAs]: https://github.com/nodef/extra-set/wiki/partitionAs
