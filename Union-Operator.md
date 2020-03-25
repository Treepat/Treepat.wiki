Expressions at the same indentation level that are separated by the union operator `|` denote alternative subtrees that can be matched.

## Example 1
**Treepat Expression**
```
E
    A
    |
    B
```
**Target Tree**
```
E:1
    B:2
    A:3
    D:4
```
**Matches Found**
```
E:1(0)
    B:2(1)
```
```
E:1(0)
    A:3(2)
```