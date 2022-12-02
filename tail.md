Get a set without its first value (default order).

> Similar: [head], [tail].

<br>

```javascript
function tail(x)
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.tail(x);
// → Set(2) { 2, 3 }

var x = new Set([1]);
set.tail(x);
// → Set(0) {}
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-set/wiki/head
[tail]: https://github.com/nodef/extra-set/wiki/tail
