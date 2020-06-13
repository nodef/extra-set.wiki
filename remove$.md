Deletes a value. 
> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

```javascript
set.remove$(x, v);
// x: a set (updated)
// v: value
// --> x
```

```javascript
const map = require('extra-map');

var x = new Map([['a', 2], ['b', 4], ['c', 6], ['d', 8]]);
map.remove$(x, 'b');
// Map(3) { 'a' => 2, 'c' => 6, 'd' => 8 }

x;
// Map(3) { 'a' => 2, 'c' => 6, 'd' => 8 }

var x = new Map([['a', 2], ['b', 4], ['c', 6], ['d', 8]]);
map.remove$(x, 'd');
// Map(3) { 'a' => 2, 'b' => 4, 'c' => 6 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))
