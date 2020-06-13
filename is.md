Checks if value is set. 

```javascript
set.is(v);
// v: value
```

```javascript
const set = require('extra-set');

set.is(new Set([1, 2]));
// true

set.is(new Set());
// true

set.is(1);
// false
```

### references

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
