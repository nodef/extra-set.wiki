Checks if set has a subset. 
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
set.isSubset(x, y);
// x: a set
// y: subset?
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 2], ['d', 4]]);
map.isSubmap(x, y);
// true

var y = new Map([['b', -2], ['d', -4]]);
map.isSubmap(x, y);
// false

map.isSubmap(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

map.isSubmap(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)
