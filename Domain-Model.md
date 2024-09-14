## Iteration 1 and 2 Domain Model
![Iter1](https://github.com/user-attachments/assets/f4383c67-9c29-42b8-8575-956fa881c2ac)
## Iteration 3 Domain Model
![Iter3](https://github.com/user-attachments/assets/fd3faef0-df1d-4932-87c8-0fdbb1591e6e)
```
def vote(self):
    """return the votes for this choice"""
    return Vote.objects.filter(choice=self).count()
```