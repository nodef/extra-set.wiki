Creates a set from values. 
> Alternatives: [from], [fromLists].

```javascript
set.from(vs);
// vs: values
```

```javascript
const map = require('extra-map');

var es = [['a', 1], ['b', 2], ['c', 3]];
map.from(es);
// Map(3) { 'a' => 1, 'b' => 2, 'c' => 3 }
```

### references

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
