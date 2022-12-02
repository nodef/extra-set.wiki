Convert an iterable to set.

> Alternatives: [from], [from$].

<br>

```javascript
function from(x, fm)
// x:  an iterable
// fm: map function (v, i, x)
```

```javascript
const set = require('extra-set');

var vs = [1, 2, 3, 4];
set.from(vs);
// → Set(4) { 1, 2, 3, 4 }

set.from(vs, v => v % 2);
// → Set(2) { 1, 0 }
```

<br>
<br>


## References

- [Array.prototype.from: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

[from]: https://github.com/nodef/extra-set/wiki/from
[from$]: https://github.com/nodef/extra-set/wiki/from$
