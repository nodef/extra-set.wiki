Checks if set has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasSubset].<br>
> Similar: [value], [values], [has].

```javascript
set.isValue(x, v);
// x: a set
// v: value?
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.has(x, 3);
// true

set.has(x, 4);
// false
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

