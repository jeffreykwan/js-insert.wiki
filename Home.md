# Proposed Simplified Design

## API
```javascript
insert.into(<filename>, <matcher>, <insert>);
```

`matcher` options:

Defines the structure of where to insert code into

```javascript
{
  obj: '',
  func: '',
  nested: {
    obj: '',
    func: '',
  }
}
```

`value` options:
```javascript
{
  code: {
    code: '',
    before: {
      obj: '',
      func: '',
      ret: true
    },
    after: {
    }
  },
  param: {
    param: '',
    type: 'literal|variable', //variable is default
    obj: {
      key: '',
      value: ''
      type: 'literal|variable' //variable is default
    },
    func: {
      param: '',
      type: 'literal|variable' //variable is default
    },
    arr: {
      param: '',
      type: 'literal|variable' //variable is default
    }
  }
}
```