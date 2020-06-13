Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [partition], [partitionAs].

```javascript
set.partition(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
// --> [satisfies, doesnt]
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

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-set/wiki/partition
[partitionAs]: https://github.com/nodef/extra-set/wiki/partitionAs
[:running:]: https://npm.runkit.com/@extra-set/partition
[:vhs:]: https://asciinema.org/a/339264
[:package:]: https://www.npmjs.com/package/@extra-set/partition
[:moon:]: https://www.npmjs.com/package/@extra-set/partition.min
[:ledger:]: https://unpkg.com/@extra-set/partition/
