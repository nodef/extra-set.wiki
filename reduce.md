Reduces values to a single value.
[:package:](https://www.npmjs.com/package/@extra-set/reduce)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/reduce)
[:vhs:](https://asciinema.org/a/339344)
[:moon:](https://www.npmjs.com/package/@extra-set/reduce.min)
[:scroll:](https://unpkg.com/@extra-set/reduce/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
set.reduce(x, fr, [acc]);
// x:   a set
// fr:  reduce function (acc, v, v, x)
// acc: initial value
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3, 4]);
set.reduce(x, (acc, v) => acc+v);
// 10

set.reduce(x, (acc, v) => acc+v, 100);
// 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)

[map]: https://github.com/nodef/extra-set/wiki/map
[reduce]: https://github.com/nodef/extra-set/wiki/reduce
[filter]: https://github.com/nodef/extra-set/wiki/filter
[filterAt]: https://github.com/nodef/extra-set/wiki/filterAt
[reject]: https://github.com/nodef/extra-set/wiki/reject
[rejectAt]: https://github.com/nodef/extra-set/wiki/rejectAt
