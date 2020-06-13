Counts values which satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].

```javascript
set.count(x, fn, [ths]);
// x:   a set
// fn:  test function (v, v, x)
// ths: this argument
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3, 4, 5]);
set.count(x, v => v % 2 === 1);
// 3

set.count(x, v => v % 2 === 0);
// 2
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-set/wiki/count
[countAs]: https://github.com/nodef/extra-set/wiki/countAs
[:running:]: https://npm.runkit.com/@extra-set/count
[:package:]: https://www.npmjs.com/package/@extra-set/count
[:moon:]: https://www.npmjs.com/package/@extra-set/count.min
[:ledger:]: https://unpkg.com/@extra-set/count/
[:vhs:]: https://asciinema.org/a/339306
