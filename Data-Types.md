Types describtions:

### BigInteger
```python
types.BigInteger(unsigned=boolean, default=int)
```

### Integer
```python
types.Integer(unsigned=boolean, default=int)
```

### MediumInteger
```python
types.MediumInteger(unsigned=boolean, default=int)
```

### SmallInteger
```python
types.SmallInteger(unsigned=boolean, default=int)
```

### TinyInteger
```python
types.TinyInteger(unsigned=boolean, default=int)
```

### Float
```python
types.Float(default=float)
```

### Boolean
```python
types.Boolean(default=boolean)
```

### Char
* Default `max_length` = 56
```python
types.Char(max_length=int, default=string)
```

### VarChar
* Default `max_length` = 56
```python
types.Char(max_length=int, default=string)
```

### DateTime
* `auto_now` - updating time with every row update
* `auto_now_add` - updating time only with row creating
```python
types.DateTime(auto_now=boolean, auto_now_add=boolean)
```

### JSON
```python
types.JSON()
```

### LongText
```python
types.LongText()
```

### MediumText
```python
types.MediumText()
```

### Text
```python
types.Text()
```

### TinyText
```python
types.TinyText()
```