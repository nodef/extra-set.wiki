Joins values together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
set.join(x, [sep]);
// x:   a set
// sep: separator (,)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.join(x);
// '1,2,3'

set.join(x, ', ');
// '1, 2, 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

[:running:]: https://npm.runkit.com/@extra-set/join
[:package:]: https://www.npmjs.com/package/@extra-set/join
[:moon:]: https://www.npmjs.com/package/@extra-set/join.min
[:ledger:]: https://unpkg.com/@extra-set/join/
[:vhs:]: https://asciinema.org/a/340256
