Welcome to the coding_practice wiki!

### 1.Python "sum" - Convert list-of-lists to a list
```python
lists_list = [ [1, 2], [3, 4], [5, 6] ]
tuples_list = [ (1, 2, 3), (4, 5, 6) ]
alist = list(sum(lists_list, []))
alist = list(sum(tuples_list, ()))   =>same 
=> alist = [1, 2, 3, 4, 5, 6]