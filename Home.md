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
    func: '',
    nested: {
      arr: true
    }
  }
}
```

`value` options:
```javascript
{
  code: '',
  key: '',
  value: '',
  param: '',
  type: 'literal|variable' //variable is default
}
```