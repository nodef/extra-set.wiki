Breaks set into chunks of given size.
[:package:](https://www.npmjs.com/package/@extra-set/chunk)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/chunk)
[:vhs:](https://asciinema.org/a/339302)
[:moon:](https://www.npmjs.com/package/@extra-set/chunk.min)
[:scroll:](https://unpkg.com/@extra-set/chunk/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

<br>

```javascript
set.chunk(x, [n], [s]);
// x: a set
// n: chunk size (1)
// s: chunk step (n)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5, 6, 7, 8]);
set.chunk(x, 3);
// [ Set(3) { 1, 2, 3 }, Set(3) { 4, 5, 6 }, Set(2) { 7, 8 } ]

set.chunk(x, 2, 3);
// [ Set(2) { 1, 2 }, Set(2) { 4, 5 }, Set(2) { 7, 8 } ]

set.chunk(x, 4, 3);
// [ Set(4) { 1, 2, 3, 4 }, Set(4) { 4, 5, 6, 7 }, Set(2) { 7, 8 } ]
```

<br>
<br>


## References

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [Array.inGroupsOf: sugarjs](https://sugarjs.com/docs/#/Array/inGroupsOf)
- [Array.inGroups: sugarjs](https://sugarjs.com/docs/#/Array/inGroups)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)
