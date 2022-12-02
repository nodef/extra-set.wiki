Convert an iterable to set.

> Alternatives: [from], [from$].

<br>

```javascript
function from$(x)
// x: an iterable (updatable if set!)
```

```javascript
const set = require('extra-set');

var vs = [1, 2, 3];
set.from$(vs);
// → Set(3) { 1, 2, 3 }

var x = new Set([1, 2, 3]);
var a = set.from$(x);
// → Set(3) { 1, 2, 3 } (=== x)

a.delete(3);
x;
// → Set(2) { 1, 2 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-set/wiki/from
[from$]: https://github.com/nodef/extra-set/wiki/from$
