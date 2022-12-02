List all value-value pairs.

> Similar: [entry], [entries].<br>
> Similar: [values], [entries].

<br>

```javascript
function entries(x)
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
[...set.entries(x)];
// → [ [ 1, 1 ], [ 2, 2 ], [ 3, 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[values]: https://github.com/nodef/extra-set/wiki/values
[entries]: https://github.com/nodef/extra-set/wiki/entries
[entry]: https://github.com/nodef/extra-set/wiki/entry
