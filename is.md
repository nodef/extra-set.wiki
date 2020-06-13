Checks if value is set. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
set.is(v);
// v: value
```

```javascript
const map = require('extra-map');

map.is(new Map([['a', 1], ['b', 2]]));
// true

map.is(new Map());
// true

map.is(1);
// false
```

### references

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)

[:running:]: https://npm.runkit.com/@extra-map/is
[:package:]: https://www.npmjs.com/package/@extra-map/is
[:moon:]: https://www.npmjs.com/package/@extra-map/is.min
[:ledger:]: https://unpkg.com/@extra-map/is/
[:vhs:]: https://asciinema.org/a/339019
[:running:]: https://npm.runkit.com/@extra-set/is
[:package:]: https://www.npmjs.com/package/@extra-set/is
[:moon:]: https://www.npmjs.com/package/@extra-set/is.min
[:ledger:]: https://unpkg.com/@extra-set/is/
