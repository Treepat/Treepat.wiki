The `*` operator applied after an expression indicates that such pattern can
repeat zero or more times at the same level in the tree.

## Example 1
**Treepat Expression**
```
A*
```
**Target Tree**
```
A:1
    B:2
        C:3
```
**Matches Found**
```
A:1(0)
```

## Example 2
**Treepat Expression**
```
A
    B*
        C*
```
**Target Tree**
```
A:1
    B:2
    B:3
        C:4
```
**Matches Found**
```
A:1(0)
    B:2(1)
    B:3(2)
        C:4(3)
```
```
A:1(0)
    B:3(2)
        C:4(3)
```