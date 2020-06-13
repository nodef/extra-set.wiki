Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
set.partitionAs(x, fn, [ths]);
// x:   a set
// fn:  map function (v, v, x)
// ths: this argument
```

```javascript
const set = require('extra-set');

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

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-set/wiki/partition
[partitionAs]: https://github.com/nodef/extra-set/wiki/partitionAs
[:running:]: https://npm.runkit.com/@extra-set/partition-as
[:package:]: https://www.npmjs.com/package/@extra-set/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-set/partition-as.min
[:ledger:]: https://unpkg.com/@extra-set/partition-as/
[:vhs:]: https://asciinema.org/a/339342
