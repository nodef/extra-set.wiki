Flattens nested set to given depth.
[:package:](https://www.npmjs.com/package/@extra-set/flat)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/flat)
[:vhs:](https://asciinema.org/a/339323)
[:moon:](https://www.npmjs.com/package/@extra-set/flat.min)
[:scroll:](https://unpkg.com/@extra-set/flat/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [flat], [flatMap].

<br>

```javascript
set.flat(x, [n], [fm], [ft]);
// x:  a nested set
// n:  maximum depth (-1 => all)
// fm: map function (v, v, x)
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([
  new Set([1, 2]),
  new Set([3, new Set([4, new Set([5])])])
]);
set.flat(x);
// Set(5) { 1, 2, 3, 4, 5 }

set.flat(x, 1);
// Set(4) { 1, 2, 3, Set(2) { 4, Set(1) { 5 } } }

set.flat(x, 2);
// Set(5) { 1, 2, 3, 4, Set(1) { 5 } }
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
