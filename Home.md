# Proposed Simplified Design

## API
```javascript
insert.into(<filename>, <matcher>, <insert>);
```

`matcher` options:
1. Match By Structure
2. Match By Order of Occurrence
```javascript
{
  obj: '',
  func: '',
  nested: {
    before: {
      obj: '',
      func: '',
      ret: true
    },
    after: {
      obj: '',
      func: '',
    }
  }
}
```

`value` options:
```javascript
{
  code: '',
  param: {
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