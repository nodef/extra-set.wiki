Picks an arbitrary value. 
> Similar: [value], [values], [isValue].

```javascript
set.value(x, [r]);
// x: a set
// r: random seed 0->1
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.value(x);
// 3

set.value(x, 0.5);
// 2
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[:package:]: https://www.npmjs.com/package/@extra-map/value
[:moon:]: https://www.npmjs.com/package/@extra-map/value.min
[:ledger:]: https://unpkg.com/@extra-map/value/
[value]: https://github.com/nodef/extra-map/wiki/value
[values]: https://github.com/nodef/extra-map/wiki/values
[isValue]: https://github.com/nodef/extra-map/wiki/isValue
[:vhs:]: https://asciinema.org/a/339068

[:package:]: https://www.npmjs.com/package/@extra-set/value
[:moon:]: https://www.npmjs.com/package/@extra-set/value.min
[:ledger:]: https://unpkg.com/@extra-set/value/
