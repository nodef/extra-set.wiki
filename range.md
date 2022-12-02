Find smallest and largest entries.

> Similar: [min], [max], [range].

<br>

```javascript
function range(x, fc, fm)
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.range(x);
// → [ -4, 2 ]

set.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -4 ]

set.range(x, null, v => Math.abs(v));
// → [ 1, -4 ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[min]: https://github.com/nodef/extra-set/wiki/min
[max]: https://github.com/nodef/extra-set/wiki/max
[range]: https://github.com/nodef/extra-set/wiki/range
