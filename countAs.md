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
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 1], ['c', 2], ['d', 2], ['e', 4]]);
map.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4]]);
map.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)
