Keeps values which pass a test. 
> Alternatives: [filter], [filter$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
set.filter$(x, fn, [ths]);
// x:   a set (updated)
// fn:  test function (v, v, x)
// ths: this argument
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.filter$(x, v => v % 2 === 1);
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

x;
// Map(3) { 'a' => 1, 'c' => 3, 'e' => 5 }

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.filter$(x, v => v % 2 === 0);
// Map(2) { 'b' => 2, 'd' => 4 }
```
