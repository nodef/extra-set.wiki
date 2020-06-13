Combines values from sets. 
> Alternatives: [concat], [concat$].

```javascript
set.concat$(x, ...ys);
// x:  a set (updated)
// ys: other sets
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['c', 3], ['d', 4]]);
map.concat$(x, y);
// Map(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4 }

x;
// Map(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4 }

var x = new Map([['a', 1], ['b', 2]]);
var z = new Map([['d', 40], ['e', 50]]);
map.concat$(x, y, z);
// Map(5) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 40, 'e' => 50 }
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)
