Welcome to the Jugo wiki!

Idea for Jugo I got from Django. QuerySet in Django is very useful and outside Django projects it lacks for me.
Jugo can be useful for little and middle projects, where you are need to proceed data from database in easy way.

Requirements: python3.7+

Installing:
> pip install Jugo

Using example:

```python
# Model file: mymodels.py
from jugo.models.Model import Model
import jugo.models.types as types


class MyModel(Model):
    x = types.Integer(default=5)
    y = types.Integer(default=7)
    boolean = types.Boolean(default=True)
    desc = types.VarChar()
    date = types.DateTime(auto_now_add=True)
    json = types.JSON()
```

```python
# Script file: main.py
from mymodels import NewsModel
from jugo import manage

manage.syncdb('mymodels')

model = NewsModel()
print(model.objects(x=5, j_select=['x', 'y', 'json'])[0].y)

for item in model.objects(x__gt=5):
    item.y = 120
    item.json = {'hello': 2}
    item.save()

model.create(x=23, y=55)
```
