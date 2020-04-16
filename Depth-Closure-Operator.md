When the `@` operator is used in addition to the `#` operator, it means that the pattern can repeat across subsequently deeper levels in the tree. The `@` operator, called **pivot** denotes the node that will be the parent of the next repeated subtree.

## Example
**Treepat Expression**
```
(
	A
		@B
		D
)#
	C
```
**Target Tree**
```
A:0
    B:1
        A:2
            B:3
                C:4
            D:6
    D:5
```
**Matches Found**
```
A:2(2)
    B:3(3)
    D:6(4)
C:4(5)
    K:7(6)
```
