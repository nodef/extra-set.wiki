Counts values which satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-set/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/count)
[:vhs:](https://asciinema.org/a/339306)
[:moon:](https://www.npmjs.com/package/@extra-set/count.min)
[:scroll:](https://unpkg.com/@extra-set/count/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
set.count(x, ft);
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3, 4, 5]);
set.count(x, v => v % 2 === 1);
// 3

set.count(x, v => v % 2 === 0);
// 2
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-set/wiki/count
[countAs]: https://github.com/nodef/extra-set/wiki/countAs
