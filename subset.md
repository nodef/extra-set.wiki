Picks an arbitrary subset.
[:package:](https://www.npmjs.com/package/@extra-set/subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/subset)
[:vhs:](https://asciinema.org/a/339358)
[:moon:](https://www.npmjs.com/package/@extra-set/subset.min)
[:scroll:](https://unpkg.com/@extra-set/subset/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
set.subset(x, [n], [r]);
// x: a set
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.subset(x);
// Set(2) { 1, 3 }

set.subset(x, 3, 0.3);
// Set(3) { 1, 2, 4 }

set.subset(x, 2, 0.3);
// Set(2) { 2, 4 }
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)
- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[subset]: https://github.com/nodef/extra-set/wiki/subset
[subsets]: https://github.com/nodef/extra-set/wiki/subsets
[isSubset]: https://github.com/nodef/extra-set/wiki/isSubset
