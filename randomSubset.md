Pick an arbitrary subset.

> Similar: [randomSubset], [subsets].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  a set
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.randomSubset(x);
// → Set(2) { 1, 3 }

set.randomSubset(x, 3);
// → Set(3) { 1, 2, 4 }

set.randomSubset(x, 2);
// → Set(2) { 2, 4 }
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

[randomSubset]: https://github.com/nodef/extra-set/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-set/wiki/subsets
