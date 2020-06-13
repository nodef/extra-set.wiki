Removes first value. 
> Alternatives: [shift], [shift$].

```javascript
set.shift(x);
// x: a set
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2, 3]);
set.shift(x);
// Set(2) { 2, 3 }

var x = new Set([1, 2, 3, 4]);
set.shift(x);
// Set(3) { 2, 3, 4 }
```

### references

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
