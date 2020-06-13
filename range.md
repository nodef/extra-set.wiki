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
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.range(x);
// [ [ 'd', -4 ], [ 'b', 2 ] ]

map.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 'a', 1 ], [ 'd', -4 ] ]

map.range(x, null, v => Math.abs(v));
// [ [ 'a', 1 ], [ 'd', -4 ] ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)
