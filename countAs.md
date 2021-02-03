Counts occurrences of values.
[:package:](https://www.npmjs.com/package/@extra-set/count-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/count-as)
[:vhs:](https://asciinema.org/a/339307)
[:moon:](https://www.npmjs.com/package/@extra-set/count-as.min)
[:scroll:](https://unpkg.com/@extra-set/count-as/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
set.countAs(x, fm);
// x:  a set
// fm: map function (v, v, x)
// → Map {value => count}
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5]);
set.countAs(x, v => v % 3);
// Map(3) { 1 => 2, 2 => 2, 0 => 1 }

set.countAs(x, v => v % 2);
// Map(2) { 1 => 3, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-set/wiki/count
[countAs]: https://github.com/nodef/extra-set/wiki/countAs
