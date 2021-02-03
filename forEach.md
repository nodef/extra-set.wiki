Calls a function for each value.
[:package:](https://www.npmjs.com/package/@extra-set/for-each)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/for-each)
[:vhs:](https://asciinema.org/a/339325)
[:moon:](https://www.npmjs.com/package/@extra-set/for-each.min)
[:scroll:](https://unpkg.com/@extra-set/for-each/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

<br>

```javascript
set.forEach(x, fc);
// x:  a set
// fc: called function (v, v, x)
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2, -3, -4]);
set.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

<br>
<br>


## References

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach: sugarjs](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach: @manuelstofer](https://www.npmjs.com/package/foreach)
