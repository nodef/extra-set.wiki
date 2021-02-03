Finds values passing a test.
[:package:](https://www.npmjs.com/package/@extra-set/find-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/find-all)
[:vhs:](https://asciinema.org/a/339322)
[:moon:](https://www.npmjs.com/package/@extra-set/find-all.min)
[:scroll:](https://unpkg.com/@extra-set/find-all/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
set.findAll(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.findAll(x, v => v % 2 === 0);
// [ 2, 4 ]                      ^                   ^

set.findAll(x, v => v % 8 === 0);
// []
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[find]: https://github.com/nodef/extra-set/wiki/find
[findAll]: https://github.com/nodef/extra-set/wiki/findAll
[search]: https://github.com/nodef/extra-set/wiki/search
[searchValue]: https://github.com/nodef/extra-set/wiki/searchValue
