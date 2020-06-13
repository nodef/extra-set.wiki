Finds values of entries passing a test. 
> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

```javascript
map.findAll(x, fn, [ths]);
// x:   a map
// fn:  test function (v, k, x)
// ths: this argument
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.findAll(x, v => v % 2 === 0);
// [ 2, 4 ]                      ^                   ^

set.findAll(x, v => v % 8 === 0);
// []
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)
