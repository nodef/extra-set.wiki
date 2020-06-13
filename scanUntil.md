Finds first value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
set.scanUntil(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 2]]);
map.scanUntil(x, v => v % 2 === 0);
// 'b'                       ^

map.scanUntil(x, v => v % 8 === 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-map/search-until
[:package:]: https://www.npmjs.com/package/@extra-map/search-until
[:moon:]: https://www.npmjs.com/package/@extra-map/search-until.min
[:ledger:]: https://unpkg.com/@extra-map/search-until/
[scanWhile]: https://github.com/nodef/extra-map/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-map/wiki/scanUntil
[:running:]: https://npm.runkit.com/@extra-map/scan-until
[:package:]: https://www.npmjs.com/package/@extra-map/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-map/scan-until.min
[:ledger:]: https://unpkg.com/@extra-map/scan-until/
[:vhs:]: https://asciinema.org/a/339045
[:running:]: https://npm.runkit.com/@extra-set/scan-until
[:package:]: https://www.npmjs.com/package/@extra-set/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-set/scan-until.min
[:ledger:]: https://unpkg.com/@extra-set/scan-until/
