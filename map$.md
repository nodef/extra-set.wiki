Updates values based on map function. 
> Alternatives: [map], [map$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
set.map$(x, fn, [ths]);
// x:   a set (updated)
// fn:  map function (v, v, x)
// ths: this argument
// --> x
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.map$(x, v => v * 2);
// Set(4) { 2, 4, 6, 8 }

x;
// Set(4) { 2, 4, 6, 8 }
```

### references

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)
