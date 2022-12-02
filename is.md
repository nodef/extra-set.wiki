Check if value is a set.

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const set = require('extra-set');

set.is(new Set([1, 2]));
// → true

set.is(new Set());
// → true

set.is(1);
// → false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
