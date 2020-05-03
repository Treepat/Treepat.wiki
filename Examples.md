## Example 1
<table><tr>
<td> 

**Treepat Expression** 
</td> 
<td> 

**Target Tree** 
</td></tr>
<tr>
<td> 

```
A
    B
        C
    D
    E
        F
        G
``` 
</td>
<td>

```
A:1
    B:2
        C:3
            E:4
                F:5
    D:6
    E:7
        F:8
            J:9
        G:10
```
</td>
</tr>

</table>

**Responses**
```
A:1(0)
    B:2(1)
        C:3(2)
    D:6(5)
    E:7(6)
        F:8(7)
        G:10(9)
```

## Example 2
<table><tr>
<td> 

**Treepat Expression** 
</td> 
<td> 

**Target Tree** 
</td></tr>
<tr>
<td> 

```
A
    B
        C*
            E
    D
    E
        F
        |
        G
``` 
</td>
<td>

```
A:1
    B:2
        C:3
            E:4
                F:5
    D:6
    E:7
        F:8
        G:10

```
</td>
</tr>

</table>

**Responses**
```
A:1(0)
    B:2(1)
        C:3(2)
            E:4(3)
    D:6(5)
    E:7(6)
        F:8(7)
```
```
A:1(0)
    B:2(1)
        C:3(2)
            E:4(3)
    D:6(5)
    E:7(6)
        G:10(8)
```

## Example 3
<table><tr>
<td> 

**Treepat Expression** 
</td> 
<td> 

**Target Tree** 
</td></tr>
<tr>
<td> 

```
(A
|
B)
    C
``` 
</td>
<td>

```
A:1
    B:2

```
</td>
</tr>

</table>

**Responses**
```
Match not found
```

## Example 4
<table><tr>
<td> 

**Treepat Expression** 
</td> 
<td> 

**Target Tree** 
</td></tr>
<tr>
<td> 

```
A
    B
        C*
            E
    .
    E
        F
        |
        G
``` 
</td>
<td>

```
A:1
    B:2
        C:3
            E:4
                F:5
    D:6
    E:7
        F:8
        G:10
```
</td>
</tr>

</table>

**Responses**
```
A:1(0)
    B:2(1)
        C:3(2)
            E:4(3)
    D:6(5)
    E:7(6)
        F:8(7)
```
```
A:1(0)
    B:2(1)
        C:3(2)
            E:4(3)
    D:6(5)
    E:7(6)
        G:10(8)
```

## Example 5
<table><tr>
<td> 

**Treepat Expression** 
</td> 
<td> 

**Target Tree** 
</td></tr>
<tr>
<td> 

```
A*
    B
``` 
</td>
<td>

```
A:1
    B:2
        C:3
            E:4
                F:5
                B:9
    D:6
    E:7
    B:56
        F:8
        G:10
        B:4
            B:11
```
</td>
</tr>

</table>

**Responses**
```
A:1(0)
    B:2(1)
```
```
A:1(0)
    B:56(8)
```
```
B:4(11)
```
```
B:9(5)
```
```
B:11(12)
```
## Example Code
For example on how you can use the Treepat library see [Samples repository](https://github.com/Treepat/Treepat-Samples)