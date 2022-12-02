Pick an arbitrary value.

> Similar: [randomValue], [values].

<br>

```javascript
function randomValue(x, fr)
// x:  a set
// fr: random number generator ([0, 1))
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.randomValue(x);
// → 3

set.randomValue(x, 0.5);
// → 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[randomValue]: https://github.com/nodef/extra-set/wiki/randomValue
[values]: https://github.com/nodef/extra-set/wiki/values
