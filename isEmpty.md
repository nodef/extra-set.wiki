Checks if set is empty. 
> Similar: [size], [isEmpty].

```javascript
set.isEmpty(x);
// x: a set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.isEmpty(x);
// false

var x = new Map();
map.isEmpty(x);
// true
```

### references

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)


[:package:]: https://www.npmjs.com/package/@extra-map/is-empty
[:moon:]: https://www.npmjs.com/package/@extra-map/is-empty.min
[:ledger:]: https://unpkg.com/@extra-map/is-empty/
[size]: https://github.com/nodef/extra-map/wiki/size
[isEmpty]: https://github.com/nodef/extra-map/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/339021

[:package:]: https://www.npmjs.com/package/@extra-set/is-empty
[:moon:]: https://www.npmjs.com/package/@extra-set/is-empty.min
[:ledger:]: https://unpkg.com/@extra-set/is-empty/
