Flattens nested set to given depth. 
> Alternatives: [flat], [flatMap].

```javascript
set.flat(x, [dep]);
// x:   a nested set
// dep: maximum depth (-1)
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

### references

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)
