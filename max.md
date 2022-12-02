Find largest value.

> Similar: [min], [max], [range].

<br>

```javascript
function max(x, fc, fm)
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.max(x);
// → 2

set.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// → -4

set.max(x, null, v => Math.abs(v));
// → -4
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)

[min]: https://github.com/nodef/extra-set/wiki/min
[max]: https://github.com/nodef/extra-set/wiki/max
[range]: https://github.com/nodef/extra-set/wiki/range
