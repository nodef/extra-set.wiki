Checks if value is a [set].

```javascript
set.is(v);
// v: a value
```

```javascript
const set = require('extra-set');

set.is(new Set([0, 1]));
// true

set.is(new Set());
// true

set.is(0);
// false
```

### references

- [is-set: @ljharb](https://www.npmjs.com/package/is-set)
- [instanceof: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[set]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set
