Picks an arbitrary entry. 
> Similar: [entry], [entries], [isEntry].

```javascript
set.entry(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.entry(x);
// [ 'c', 3 ]

map.entry(x, 0.5);
// [ 'b', 2 ]
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)
