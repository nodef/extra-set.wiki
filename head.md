Gets first value. 
> Similar: [head], [tail].

```javascript
set.head(x);
// x: a set
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.head(x);
// [ 'a', 1 ]

var x = new Map();
map.head(x);
// [ undefined, undefined ]
```

### references

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)
