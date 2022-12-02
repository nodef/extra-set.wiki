Pick an arbitrary entry.

> Similar: [randomEntry], [entries].

<br>

```javascript
function randomEntry(x, fr)
// x:  a set
// fr: random number generator ([0, 1))
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.randomEntry(x);
// → [ 3, 3 ]

set.randomEntry(x);
// → [ 2, 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[randomEntry]: https://github.com/nodef/extra-set/wiki/randomEntry
[entries]: https://github.com/nodef/extra-set/wiki/entries
