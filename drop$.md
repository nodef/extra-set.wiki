Removes first n values.
[:package:](https://www.npmjs.com/package/@extra-set/drop-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/drop-update)
[:vhs:](https://asciinema.org/a/339311)
[:moon:](https://www.npmjs.com/package/@extra-set/drop-update.min)
[:scroll:](https://unpkg.com/@extra-set/drop-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [drop], [drop$].<br>
> Similar: [take], [drop].

<br>

```javascript
set.drop$(x, [n]);
// x: a set (updated)
// n: number of values (1)
// → x
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5]);
set.drop$(x, 2);
// Set(3) { 3, 4, 5 }

x;
// Set(3) { 3, 4, 5 }

var x = new Set([1, 2, 3, 4, 5]);
set.drop$(x, 3);
// Set(2) { 4, 5 }
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[drop]: https://github.com/nodef/extra-set/wiki/drop
[drop$]: https://github.com/nodef/extra-set/wiki/drop$
[take]: https://github.com/nodef/extra-set/wiki/take
