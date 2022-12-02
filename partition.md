Segregate values by test result.

> Alternatives: [partition], [partitionAs].

<br>

```javascript
function partition(x, ft)
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.partition(x, v => v % 2 == 0);
// → [ Set(2) { 2, 4 }, Set(2) { 1, 3 } ]

var x = new Set([1, 2, 3, 4, 5]);
set.partition(x, v => v % 2 == 1);
// → [ Set(3) { 1, 3, 5 }, Set(2) { 2, 4 } ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-set/wiki/partition
[partitionAs]: https://github.com/nodef/extra-set/wiki/partitionAs
