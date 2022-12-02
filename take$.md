Keep first n values only (default order).

> Alternatives: [take], [take$].<br>
> Similar: [take], [drop].

<br>

```javascript
function take$(x, n)
// x: a set (updated)
// n: number of values [1]
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.take$(x, 2);
// → Set(2) { 1, 2 }

x;
// → Set(2) { 1, 2 }

var x = new Set([1, 2, 3, 4]);
set.take$(x, 3);
// → Set(3) { 1, 2, 3 }
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)

[take]: https://github.com/nodef/extra-set/wiki/take
[take$]: https://github.com/nodef/extra-set/wiki/take$
[drop]: https://github.com/nodef/extra-set/wiki/drop
