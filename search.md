Finds a value passing a test.
[:package:](https://www.npmjs.com/package/@extra-set/search)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/search)
[:vhs:](https://asciinema.org/a/340257)
[:moon:](https://www.npmjs.com/package/@extra-set/search.min)
[:scroll:](https://unpkg.com/@extra-set/search/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [search], [searchAll].

<br>

```javascript
set.search(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require("extra-set");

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

[search]: https://github.com/nodef/extra-set/wiki/search
[searchAll]: https://github.com/nodef/extra-set/wiki/searchAll
