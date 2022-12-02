Append values from sets.

> Alternatives: [concat], [concat$].

<br>

```javascript
function concat$(x, ...ys)
// x:  a set (updated)
// ys: other sets
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2]);
var y = new Set([3, 4]);
set.concat$(x, y);
// → Set(4) { 1, 2, 3, 4 }

x;
// → Set(4) { 1, 2, 3, 4 }

var x = new Set([1, 2]);
var y = new Set([3, 4]);
var z = new Set([40, 50]);
set.concat$(x, y, z);
// → Set(6) { 1, 2, 3, 4, 40, 50 }
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[concat]: https://github.com/nodef/extra-set/wiki/concat
[concat$]: https://github.com/nodef/extra-set/wiki/concat$
