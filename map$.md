Updates values based on map function.
[:package:](https://www.npmjs.com/package/@extra-set/map-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/map-update)
[:vhs:](https://asciinema.org/a/339337)
[:moon:](https://www.npmjs.com/package/@extra-set/map-update.min)
[:scroll:](https://unpkg.com/@extra-set/map-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [map], [map$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
set.map$(x, ft);
// x:  a set (updated)
// ft: map function (v, v, x)
// → x
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3, 4]);
set.map$(x, v => v * 2);
// Set(4) { 2, 4, 6, 8 }

x;
// Set(4) { 2, 4, 6, 8 }
```

<br>
<br>


## References

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)

[map]: https://github.com/nodef/extra-set/wiki/map
[map$]: https://github.com/nodef/extra-set/wiki/map$
[reduce]: https://github.com/nodef/extra-set/wiki/reduce
[filter]: https://github.com/nodef/extra-set/wiki/filter
[filterAt]: https://github.com/nodef/extra-set/wiki/filterAt
[reject]: https://github.com/nodef/extra-set/wiki/reject
[rejectAt]: https://github.com/nodef/extra-set/wiki/rejectAt
