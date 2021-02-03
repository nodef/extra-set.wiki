Removes first value.
[:package:](https://www.npmjs.com/package/@extra-set/shift)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/shift)
[:vhs:](https://asciinema.org/a/339355)
[:moon:](https://www.npmjs.com/package/@extra-set/shift.min)
[:scroll:](https://unpkg.com/@extra-set/shift/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Alternatives: [shift], [shift$].

<br>

```javascript
set.shift(x);
// x: a set
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, 3]);
set.shift(x);
// Set(2) { 2, 3 }

var x = new Set([1, 2, 3, 4]);
set.shift(x);
// Set(3) { 2, 3, 4 }
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[shift]: https://github.com/nodef/extra-set/wiki/shift
[shift$]: https://github.com/nodef/extra-set/wiki/shift$
