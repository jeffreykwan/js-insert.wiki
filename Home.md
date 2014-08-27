# Purpose
* Add parameters to function definitions and calls
* Add code to the body of a function
* Add key/value to an object

# v2.0 API Design
## Loading
First load the file that we want to insert code into
```javascript
var inserter = require('js-insert'),
    fileBlob = inserter.into('filename');
```

## Selectors
Now we have to identify where we want to insert code

### .arr(name):
Append something to an array variable referenced by 'name'

### .func(name):
Add a parameter to a function call or the body of a function declaration

### .obj():

```javascript
{
   obj: 'object' | 'obj.func', | { key: '' }
   func: ''
}
```