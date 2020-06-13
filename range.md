Finds smallest and largest entries. 
> Similar: [min], [max], [range].

```javascript
set.range(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
// --> [smallest, largest]
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.range(x);
// [ [ -4, -4 ], [ 2, 2 ] ]

set.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 1, 1 ], [ -4, -4 ] ]

set.range(x, null, v => Math.abs(v));
// [ [ 1, 1 ], [ -4, -4 ] ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)
