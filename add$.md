Adds value to set. 
> Alternatives: [add], [add$].<br>
> Similar: [add], [remove].

```javascript
set.add$(x, v);
// x: a set (updated)
// v: value
// --> x
```

```javascript
const set = require('extra-set');

var x = new Set([2, 4, 6, 8]);
set.add$(x, 40);
// Set(5) { 2, 4, 6, 8, 40 }

x;
// Set(5) { 2, 4, 6, 8, 40 }

var x = new Set([2, 4, 6, 8]);
set.add$(x, 80);
// Set(5) { 2, 4, 6, 8, 80 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))
