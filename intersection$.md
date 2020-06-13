Gives values present in both sets. 
> Alternatives: [intersection], [intersection$].<br>
> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

```javascript
set.intersection$(x, y);
// x: a set (updated)
// y: another set
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
var y = new Map([['b', 20], ['c', 30], ['e', 50]]);
map.intersection$(x, y);
// Map(2) { 'b' => 2, 'c' => 3 }

x;
// Map(2) { 'b' => 2, 'c' => 3 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.intersection$(x, y, (a, b) => b);
// Map(2) { 'b' => 20, 'c' => 30 }
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)
