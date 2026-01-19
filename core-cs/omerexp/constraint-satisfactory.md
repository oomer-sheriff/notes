Constraint satisfactory is a backtracking archetype which tries to go down a dfs path while ensuring certain constraints are followed clearly

the best example of constraint satisfactory backtracking is :\
- N-queens 1
- N-queens 2


```python
        d1=set()
        d2=set()
        row=set()
        def dfs(y):
            if y==n:
                res.append(["".join(r) for r in valid])
                return
            for i in range(n):
                if i in row or i-y in d1 or i+y in d2:
                    continue
                row.add(i)
                d1.add(i-y)
                d2.add(i+y)
                valid[i][y]=valid[i][y].replace('.', 'Q')
                dfs(y+1)
                row.remove(i)
                d1.remove(i-y)
                d2.remove(i+y)
                valid[i][y]=valid[i][y].replace('Q', '.')
        dfs(0)
        return res
```

