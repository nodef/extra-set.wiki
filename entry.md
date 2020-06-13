Picks an arbitrary entry. 
> Similar: [entry], [entries], [isEntry].

```javascript
set.entry(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.entry(x);
// [ 3, 3 ]

set.entry(x, 0.5);
// [ 2, 2 ]
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)
