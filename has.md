Check if set has a value.

> Alternatives: [has], [hasSubset].<br>
> Similar: [value], [values], [has].

<br>

```javascript
function has(x, v)
// x: a set
// v: search value
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.has(x, 3);
// → true

set.has(x, 4);
// → false
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[has]: https://github.com/nodef/extra-set/wiki/has
[hasSubset]: https://github.com/nodef/extra-set/wiki/hasSubset
[value]: https://github.com/nodef/extra-set/wiki/value
[values]: https://github.com/nodef/extra-set/wiki/values
