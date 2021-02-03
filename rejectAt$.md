Gets set without given values.
[:package:](https://www.npmjs.com/package/@extra-set/reject-at-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/reject-at-update)
[:vhs:](https://asciinema.org/a/339347)
[:moon:](https://www.npmjs.com/package/@extra-set/reject-at-update.min)
[:scroll:](https://unpkg.com/@extra-set/reject-at-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [rejectAt], [rejectAt$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
set.rejectAt$(x, vs);
// x:  a set (updated)
// vs: values
// → x
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3, 4, 5]);
set.rejectAt$(x, [1, 3, 5]);
// Set(2) { 2, 4 }

x;
// Set(2) { 2, 4 }

var x = new Set([1, 2, 3, 4, 5]);
set.rejectAt$(x, [4, 6]);
// Set(4) { 1, 2, 3, 5 }
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove: lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without: lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact: lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull: lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll: lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy: lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith: lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter: sugarjs](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude: sugarjs](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact: sugarjs](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where: @75lb](https://www.npmjs.com/package/array-tools)

[rejectAt]: https://github.com/nodef/extra-set/wiki/rejectAt
[rejectAt$]: https://github.com/nodef/extra-set/wiki/rejectAt$
[map]: https://github.com/nodef/extra-set/wiki/map
[reduce]: https://github.com/nodef/extra-set/wiki/reduce
[filter]: https://github.com/nodef/extra-set/wiki/filter
[filterAt]: https://github.com/nodef/extra-set/wiki/filterAt
[reject]: https://github.com/nodef/extra-set/wiki/reject
