Segregates values by similarity.
[:package:](https://www.npmjs.com/package/@extra-set/partition-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/partition-as)
[:vhs:](https://asciinema.org/a/339342)
[:moon:](https://www.npmjs.com/package/@extra-set/partition-as.min)
[:scroll:](https://unpkg.com/@extra-set/partition-as/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [partition], [partitionAs].

<br>

```javascript
set.partitionAs(x, fm);
// x:  a set
// fm: map function (v, v, x)
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3, 4]);
set.partitionAs(x, v => v % 2 === 0);
// Map(2) { false => Set(2) { 1, 3 }, true => Set(2) { 2, 4 } }

var x = new Set([1, 2, 3, 4, 5]);
set.partitionAs(x, v => v % 3);
// Map(3) {
//   1 => Set(2) { 1, 4 },
//   2 => Set(2) { 2, 5 },
//   0 => Set(1) { 3 }
// }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-set/wiki/partition
[partitionAs]: https://github.com/nodef/extra-set/wiki/partitionAs
