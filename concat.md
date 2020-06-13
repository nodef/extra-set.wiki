Combines values from sets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [concat], [concat$].

```javascript
set.concat(...xs);
// xs: sets
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2]]);
var y = new Map([['c', 3], ['d', 4]]);
map.concat(x, y);
// Map(4) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 4 }

var z = new Map([['d', 40], ['e', 50]]);
map.concat(x, y, z);
// Map(5) { 'a' => 1, 'b' => 2, 'c' => 3, 'd' => 40, 'e' => 50 }
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)

[:running:]: https://npm.runkit.com/@extra-map/concat
[:package:]: https://www.npmjs.com/package/@extra-map/concat
[:moon:]: https://www.npmjs.com/package/@extra-map/concat.min
[:ledger:]: https://unpkg.com/@extra-map/concat/
[concat]: https://github.com/nodef/extra-map/wiki/concat
[concat$]: https://github.com/nodef/extra-map/wiki/concat$
[:vhs:]: https://asciinema.org/a/338991
[:running:]: https://npm.runkit.com/@extra-set/concat
[:package:]: https://www.npmjs.com/package/@extra-set/concat
[:moon:]: https://www.npmjs.com/package/@extra-set/concat.min
[:ledger:]: https://unpkg.com/@extra-set/concat/
