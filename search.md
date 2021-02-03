Finds a value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchAll].

<br>

```javascript
set.search(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.search(x, v => v % 2 === 0);
// 2                ^

set.search(x, v => v % 8 === 0);
// undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[scanWhile]: https://github.com/nodef/extra-set/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-set/wiki/scanUntil
[search]: https://github.com/nodef/extra-set/wiki/search
[searchAll]: https://github.com/nodef/extra-set/wiki/searchAll
[:running:]: https://npm.runkit.com/@extra-set/search
[:vhs:]: https://asciinema.org/a/340257
[:package:]: https://www.npmjs.com/package/@extra-set/search
[:moon:]: https://www.npmjs.com/package/@extra-set/search.min
[:ledger:]: https://unpkg.com/@extra-set/search/
