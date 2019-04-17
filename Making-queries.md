There are three methods: `.objects()`, `.count()`, `.create()`

### `.objects()`

 `.objects()` returns `DataObjects`, which is array for `DataObject`.

### How to select data by criterion

All what you need - it just add argument of needed param and value

```python
mymodel.objects(varchar_field='value', integer_field=235)
```

Also there are some methods for data manipulations: 

`j_select=('fieldname_1', 'fieldname_2')` - in result you will get only data from fields `fieldname_1` and `fieldname_2`

```python
# File: models.py
class MyModel(model):
    fieldname_1 = types.Integer()
    fieldname_2 = types.Integer()
    fieldname_3 = types.Integer()
    fieldname_4 = types.Integer()

# File: main.py
obj = mymodel.objects(j_select=('fieldname_1', 'fieldname_2'))
print(obj.fieldname_1) # Will return data
print(obj.fieldname_3) # Will return error
```

`j_order=('-fieldname_1', 'fieldname_2')` - in result you will get data with ordering by fields. Field name without `-` is ordering by ASC, with `-` is by DESC
```python
obj = mymodel.objects(j_order=('-fieldname_1', 'fieldname_2'))
```

`j_limit=5` - in result you will get only 5 rows
```python
obj = mymodel.objects(j_limit=100)
```

### Using various operators

You can use next operators:

`__gt` - greater then, `>`

```python
obj = mymodel.objects(field__gt=5)
```

`__lt` - lower then, `<`

```python
obj = mymodel.objects(field__lt=5)
```

`__egt` - equals or greater then, '>='

```python
obj = mymodel.objects(field__egt=5)
```

`__elt` - equals or lower then, '<='

```python
obj = mymodel.objects(field__elt=5)
```

`__not` - not equals, `<>`

```python
obj = mymodel.objects(field__not=5)
```

`__like` - `LIKE` sql where clause

```python
obj = mymodel.objects(field__like='Hello%')
```

`__in` - `IN` sql where clause

```python
obj = mymodel.objects(field__in=[1,2,3,4,5])
```

`__notin` - `NOT IN` sql where clause

```python
obj = mymodel.objects(field__notin=[1,2,3,4,5])
```

### You can combine all this clauses
```python
obj = mymodel.objects(field1__gt=5, j_select=['field2', 'field3', 'field4'], j_order=['-field1'], j_limit=15)
```

### `.count()` method
This method return count of rows. All operators from `.objects()` you can use there

```python
count = mymodel.count(field1__gt=5, field2='test') # return integer

```

### `.create` method
This method creates some new row in table

After creating you will get `DataObject`, like in `.objects()` method

```python
obj = mymodel.create(x=10, y=15, z=25, date=datetime.now(), json={'some': 'data'})
print(obj.x + obj.y)
```
