Finds largest entry. 
> Similar: [min], [max], [range].

```javascript
set.max(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.max(x);
// [ 'b', 2 ]

map.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 'd', -4 ]

map.max(x, null, v => Math.abs(v));
// [ 'd', -4 ]
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)
