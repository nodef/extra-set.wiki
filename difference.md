Gives a set excluding values in [collections].

```javascript
const set = require('extra-set');

var s = new Set([1, 2, 3, 4]);
set.difference(s, [1, 3]);
// Set(2) { 2, 4 }

set.difference(s, [1], [3]);
// Set(2) { 2, 4 }

set.difference(s, [4, 5]);
// Set(3) { 1, 2, 3 }
```

### references

- [is-set: @ljharb](https://www.npmjs.com/package/is-set)
- [instanceof: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[collections]: https://javascript.info/iterable