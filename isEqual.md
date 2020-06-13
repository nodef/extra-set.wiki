Checks if two sets are equal. 
> Similar: [compare], [isEqual].

```javascript
set.isEqual(x, y);
// x: a set
// y: another set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2]);
var y = new Set([1, 2]);
set.isEqual(x, y);
// true

var y = new Set([11, 12]);
set.isEqual(x, y);
// false
```

### references

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)
