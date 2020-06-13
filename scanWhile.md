Finds first value not passing a test. 
> Alternatives: [scanWhile], [scanUntil].

```javascript
set.scanWhile(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4]);
set.scanWhile(x, v => v % 2 !== 0);
// 2                ^

set.scanWhile(x, v => v % 8 !== 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)
