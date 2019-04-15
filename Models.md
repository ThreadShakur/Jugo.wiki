Model there is database table structure, like in Django

Creating model there like in django, all what you need is import parent class Model and module with data types

```python
# Model
from jugo.models.Model import Model
import jugo.models.types as types

class MyModel(Model):
    some_integer = types.Integer(default=5)
    some_boolean = types.Boolean()
    some_string = types.VarChar()
    some_date = types.DateTime(auto_now_add=True)
    some_json = types.JSON()
```

There is not all types in this example.

Also there are exists fields, which you cant use. It's - `id`, `j_select`, `j_limit`, `j_order` and `__` ( `field__` on example)

`id` field is default field for all models.