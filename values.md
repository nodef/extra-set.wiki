Lists all values. 
> Similar: [value], [values], [isValue].

```javascript
set.values(x);
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
[...set.values(x)];
// [ 1, 2, 3 ]
```

### references

- [Array.prototype.values: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/values)
