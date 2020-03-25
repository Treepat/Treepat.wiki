The dot operator serves the same purpose as `.` does in regular expressions. The `.` operator accepts any single node.

## Example 1
**Treepat Expression**
```
.
```
**Target Tree**
```
A:1
    V:2
        C:3
```
**Matches Found**
```
A:1(0)
```
```
V:2(1)
```
```
C:3(2)
```