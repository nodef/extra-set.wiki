Join values together into a string.

<br>

```javascript
function join(x, sep)
// x:   a set
// sep: separator [,]
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.join(x);
// → "1,2,3"

set.join(x, ", ");
// → "1, 2, 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
