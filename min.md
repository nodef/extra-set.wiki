Finds smallest entry. 
> Similar: [min], [max], [range].

```javascript
set.min(x, [fc], [fm]);
// x:  a set
// fc: compare function (a, b)
// fm: map function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, -3, -4]);
set.min(x);
// [ -4, -4 ]

set.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, 1 ]

set.min(x, null, v => Math.abs(v));
// [ 1, 1 ]
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)
