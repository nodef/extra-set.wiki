Deletes a value.
[:package:](https://www.npmjs.com/package/@extra-set/remove-update)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/remove-update)
[:vhs:](https://asciinema.org/a/339349)
[:moon:](https://www.npmjs.com/package/@extra-set/remove-update.min)
[:scroll:](https://unpkg.com/@extra-set/remove-update/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
set.remove$(x, v);
// x: a set (updated)
// v: value
// → x
```

```javascript
const set = require('extra-set');

var x = new Set([2, 4, 6, 8]);
set.remove$(x, 4);
// Set(3) { 2, 6, 8 }

x;
// Set(3) { 2, 6, 8 }

var x = new Set([2, 4, 6, 8]);
set.remove$(x, 8);
// Set(3) { 2, 4, 6 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[remove]: https://github.com/nodef/extra-set/wiki/remove
[remove$]: https://github.com/nodef/extra-set/wiki/remove$
[get]: https://github.com/nodef/extra-set/wiki/get
[set]: https://github.com/nodef/extra-set/wiki/set
