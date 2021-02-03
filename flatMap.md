Flattens nested set, using map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [flat], [flatMap].

<br>

```javascript
set.flatMap(x, [fm], [ft]);
// x:  a nested set
// fm: map function (v, v, x)
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([
  new Set([1, 2]),
  new Set([3, new Set([4, new Set([5])])])
]);
set.flatMap(x);
// Set(4) { 1, 2, 3, Set(2) { 4, Set(1) { 5 } } }

set.flatMap(x, v => set.flat(v, 1));
// Set(5) { 1, 2, 3, 4, Set(1) { 5 } }

set.flatMap(x, v => set.flat(v));
// Set(5) { 1, 2, 3, 4, 5 }
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)

[flat]: https://github.com/nodef/extra-set/wiki/flat
[flatMap]: https://github.com/nodef/extra-set/wiki/flatMap
[:running:]: https://npm.runkit.com/@extra-set/flat-map
[:package:]: https://www.npmjs.com/package/@extra-set/flat-map
[:moon:]: https://www.npmjs.com/package/@extra-set/flat-map.min
[:ledger:]: https://unpkg.com/@extra-set/flat-map/
[:vhs:]: https://asciinema.org/a/339324
