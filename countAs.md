Counts occurrences of values. 
> Alternatives: [count], [countAs].

```javascript
set.countAs(x, fn, [ths]);
// x:   a set
// fn:  map function (v, v, x)
// ths: this argument
// --> Map {value => count}
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5]);
set.countAs(x, v => v % 3);
// Map(3) { 1 => 2, 2 => 2, 0 => 1 }

set.countAs(x, v => v % 2);
// Map(2) { 1 => 3, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)
