`.objects()` method return `DataObjects` class, which is array for `DataObject` class

### `DataObjects` methods

`.delete()` - deleting all data objects, returned by query

```python
mymodel.objects(x__gt=5).delete()
```

`.update()` - updateing all data objects, returned by query

```python
mymodel.objects(x__gt=5).update(x=0)
```

### `DataObject` methods
`.save()` - save changes

```python
for item in mymodel.objects(x=5):
   item.y = 25
   item.z = 100
   item.save()
```

`.delete()` - deleting objects

```python
for item in mymodel.objects(x=5):
    if x + y == 130:
        item.delete()
```