Checks if sets have no common values. 
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
set.isDisjoint(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
var y = new Set([3, 4]);
set.isDisjoint(x, y);
// false

var y = new Set([4]);
set.isDisjoint(x, y);
// true
```

### references

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)
