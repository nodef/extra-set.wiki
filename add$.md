Adds value to set. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [add], [add$].<br>
> Similar: [add], [remove].

<br>

```javascript
set.add$(x, v);
// x: a set (updated)
// v: value
// --> x
```

```javascript
const set = require('extra-set');

var x = new Set([2, 4, 6, 8]);
set.add$(x, 40);
// Set(5) { 2, 4, 6, 8, 40 }

x;
// Set(5) { 2, 4, 6, 8, 40 }

var x = new Set([2, 4, 6, 8]);
set.add$(x, 80);
// Set(5) { 2, 4, 6, 8, 80 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[add]: https://github.com/nodef/extra-set/wiki/add
[add$]: https://github.com/nodef/extra-set/wiki/add$
[remove]: https://github.com/nodef/extra-set/wiki/remove
[:running:]: https://npm.runkit.com/@extra-set/add-update
[:package:]: https://www.npmjs.com/package/@extra-set/add-update
[:moon:]: https://www.npmjs.com/package/@extra-set/add-update.min
[:ledger:]: https://unpkg.com/@extra-set/add-update/
[:vhs:]: https://asciinema.org/a/339299
