Finds first value not passing a test.
[:package:](https://www.npmjs.com/package/@extra-set/scan-while)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/scan-while)
[:vhs:](https://asciinema.org/a/339353)
[:moon:](https://www.npmjs.com/package/@extra-set/scan-while.min)
[:scroll:](https://unpkg.com/@extra-set/scan-while/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
set.scanWhile(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.scanWhile(x, v => v % 2 !== 0);
// 2                ^

set.scanWhile(x, v => v % 8 !== 0);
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
