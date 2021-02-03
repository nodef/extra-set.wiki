Finds values passing a test.
[:package:](https://www.npmjs.com/package/@extra-set/search-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/search-all)
[:vhs:](https://asciinema.org/a/340258)
[:moon:](https://www.npmjs.com/package/@extra-set/search-all.min)
[:scroll:](https://unpkg.com/@extra-set/search-all/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [search], [searchAll].

<br>

```javascript
set.searchAll(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.searchAll(x, v => v % 2 === 0);
// [ 2, 4 ]         ^     ^

set.searchAll(x, v => v % 8 === 0);
// []
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-set/wiki/search
[searchAll]: https://github.com/nodef/extra-set/wiki/searchAll
