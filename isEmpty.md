Checks if set is empty. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [size], [isEmpty].

<br>

```javascript
set.isEmpty(x);
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.isEmpty(x);
// false

var x = new Set();
set.isEmpty(x);
// true
```

<br>
<br>


## References

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)

[size]: https://github.com/nodef/extra-set/wiki/size
[isEmpty]: https://github.com/nodef/extra-set/wiki/isEmpty
[:running:]: https://npm.runkit.com/@extra-set/is-empty
[:package:]: https://www.npmjs.com/package/@extra-set/is-empty
[:moon:]: https://www.npmjs.com/package/@extra-set/is-empty.min
[:ledger:]: https://unpkg.com/@extra-set/is-empty/
[:vhs:]: https://asciinema.org/a/339332
