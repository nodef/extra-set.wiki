Lists all subsets of a set.

```javascript
set.subsets(x, [n]);
// x: a set
// n: number of values (-1 => any)
```

```javascript
const set = require('extra-set');

new Set(set.subsets([1, 2]));
// Set(4) { Set(0) {}, Set(1) { 1 }, Set(1) { 2 }, Set(2) { 1, 2 } }

new Set(set.subsets([1, 2, 3]));
// Set(8) {
//   Set(0) {},
//   Set(1) { 1 },
//   Set(1) { 2 },
//   Set(2) { 1, 2 },
//   Set(1) { 3 },
//   Set(2) { 1, 3 },
//   Set(2) { 2, 3 },
//   Set(3) { 1, 2, 3 }
// }

new Set(set.subsets([1, 2, 3], [4, 5]));
// Set(1) { Set(0) {} }
```

### references

- [@thi.ng/associative: @thi-ng](https://www.npmjs.com/package/@thi.ng/associative)
- [zet: @terkelg](https://www.npmjs.com/package/zet)
- [set-utils: @torbs](https://www.npmjs.com/package/set-utils)
- [set-tools: @ryanmcdermott](https://www.npmjs.com/package/set-tools)
- [Python Sets: w3schools](https://www.w3schools.com/python/python_sets.asp)
- [Data.Set: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html)
- [Set: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

[collections]: https://javascript.info/iterable
