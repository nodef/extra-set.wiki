Count values which satisfy a test.

> Alternatives: [count], [countAs].

<br>

```javascript
function count(x, ft)
// x:  a set
// ft: test function (v, v, x)
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5]);
set.count(x, v => v % 2 === 1);
// → 3

set.count(x, v => v % 2 === 0);
// → 2
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-set/wiki/count
[countAs]: https://github.com/nodef/extra-set/wiki/countAs
