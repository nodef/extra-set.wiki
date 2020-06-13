Checks if set is empty. 
> Similar: [size], [isEmpty].

```javascript
set.isEmpty(x);
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.isEmpty(x);
// false

var x = new Set();
set.isEmpty(x);
// true
```

### references

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)
