Adds value to set.
[:package:](https://www.npmjs.com/package/@extra-set/add)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/add)
[:vhs:](https://asciinema.org/a/339300)
[:moon:](https://www.npmjs.com/package/@extra-set/add.min)
[:scroll:](https://unpkg.com/@extra-set/add/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [add], [add$].<br>
> Similar: [add], [remove].

<br>

```javascript
set.add(x, v);
// x: a set
// v: value
```

```javascript
const set = require("extra-set");

var x = new Set([2, 4, 6 ,8]);
set.add(x, 40);
// Set(5) { 2, 4, 6, 8, 40 }

set.add(x, 80);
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
