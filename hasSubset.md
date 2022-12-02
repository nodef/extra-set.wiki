Checks if set has a subset.

> Alternatives: [has], [hasSubset].<br>
> Similar: [subset], [subsets], [hasSubset].

<br>

```javascript
function hasSubset(x, y)
// x: a set
// y: search subset
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
var y = new Set([2, 4]);
set.hasSubset(x, y);
// → true

var y = new Set([2, -4]);
set.hasSubset(x, y);
// → false
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[has]: https://github.com/nodef/extra-set/wiki/has
[hasSubset]: https://github.com/nodef/extra-set/wiki/hasSubset
[subset]: https://github.com/nodef/extra-set/wiki/subset
[subsets]: https://github.com/nodef/extra-set/wiki/subsets
