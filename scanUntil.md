Finds first value passing a test.
[:package:](https://www.npmjs.com/package/@extra-set/scan-until)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/scan-until)
[:vhs:](https://asciinema.org/a/339352)
[:moon:](https://www.npmjs.com/package/@extra-set/scan-until.min)
[:scroll:](https://unpkg.com/@extra-set/scan-until/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
set.scanUntil(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.scanUntil(x, v => v % 2 === 0);
// 2                ^

set.scanUntil(x, v => v % 8 === 0);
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
