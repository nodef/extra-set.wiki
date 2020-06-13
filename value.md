Picks an arbitrary value. 
> Similar: [value], [values], [isValue].

```javascript
set.value(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.value(x);
// 3

set.value(x, 0.5);
// 2
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)
