Lists all possible subsets.
[:package:](https://www.npmjs.com/package/@extra-set/subsets)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-set)
[:running:](https://npm.runkit.com/@extra-set/subsets)
[:vhs:](https://asciinema.org/a/339359)
[:moon:](https://www.npmjs.com/package/@extra-set/subsets.min)
[:scroll:](https://unpkg.com/@extra-set/subsets/)
[:newspaper:](https://nodef.github.io/extra-set/)
[:blue_book:](https://github.com/nodef/extra-set/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
set.subsets(x, [n]);
// x: a set
// n: number of values (-1 => any)
```

```javascript
const set = require("extra-set");

var x = new Set([1, 2]);
[...set.subsets(x)];
// [ Set(0) {}, Set(1) { 1 }, Set(1) { 2 }, Set(2) { 1, 2 } ]

var x = new Set([1, 2, 3]);
[...set.subsets(x)];
// [
//   Set(0) {},
//   Set(1) { 1 },
//   Set(1) { 2 },
//   Set(2) { 1, 2 },
//   Set(1) { 3 },
//   Set(2) { 1, 3 },
//   Set(2) { 2, 3 },
//   Set(3) { 1, 2, 3 }
// ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)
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
