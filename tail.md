Gets set without the first value. 
> Similar: [head], [tail].

```javascript
set.tail(x);
// x: a set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.tail(x);
// Map(2) { 'b' => 2, 'c' => 3 }

var x = new Map([['a', 1]]);
map.tail(x);
// Map(0) {}
```

### references

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)
