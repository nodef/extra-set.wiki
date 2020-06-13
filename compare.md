Compares two sets. 
> Similar: [compare], [isEqual].

```javascript
set.compare(x, y);
// x: a set
// y: another set
// --> x=y: 0, otherwise: -ve/+ve
```

```javascript
const set = require('extra-set');

var x = new Set([1, 2]);
var y = new Set([1, 2, 3]);
set.compare(x, y);
// -1

var y = new Set([1, 2]);
set.compare(x, y);
// 0

var y = new Set([1, -2]);
set.compare(x, y);
// 1
```

### references

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)
