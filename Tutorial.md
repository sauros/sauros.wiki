

## Loops

There are two variants of loops; one that has an explicit post condition, and another with no post condition.

** Explicit post condition
```

[var i 0]
[loop [< i 10] [set i [+ 1 i]]
  [put i]
]

```

**No post condition

The example here will run forever as i is not being increased at all, though it could occur in the body of the loop

```

[var i 0]
[loop [< i 10]
  [put i]
]

```


