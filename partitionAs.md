Segregates values by similarity. 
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
