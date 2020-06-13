Reduces values to a single value. 
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
set.reduce(x, fn, [acc]);
// x:   a set
// fn:  reduce function (acc, v, v, x)
// acc: initial value
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.reduce(x, (acc, v) => acc+v);
// 10

map.reduce(x, (acc, v) => acc+v, 100);
// 110
```

### references

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)
