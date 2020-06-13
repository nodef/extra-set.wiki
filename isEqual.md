Checks if two sets are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [compare], [isEqual].

```javascript
set.isEqual(x, y);
// x: a set
// y: another set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['a', 1], ['b', 2]]);
map.isEqual(x, y);
// true

var y = new Map([['a', 11], ['b', 12]]);
map.isEqual(x, y);
// false

map.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

map.isEqual(x, y, null, v => v % 10);
// true
```

### references

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[:running:]: https://npm.runkit.com/@extra-map/is-equal
[:package:]: https://www.npmjs.com/package/@extra-map/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-map/is-equal.min
[:ledger:]: https://unpkg.com/@extra-map/is-equal/
[compare]: https://github.com/nodef/extra-map/wiki/compare
[isEqual]: https://github.com/nodef/extra-map/wiki/isEqual
[:vhs:]: https://asciinema.org/a/339023
[:running:]: https://npm.runkit.com/@extra-set/is-equal
[:package:]: https://www.npmjs.com/package/@extra-set/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-set/is-equal.min
[:ledger:]: https://unpkg.com/@extra-set/is-equal/
