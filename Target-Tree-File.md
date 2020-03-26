The inputs that are needed to find patterns in a tree are the Treepat expression (`.tp`) and the Target Tree (`.tef`). The structure of a `.tef` file is the following:
- Each indentation level is a level in the tree.
- Each node has the form: `NAME:TAG` for example the node: `A:VERB` has the name **A** and the tag **VERB**.

```
A:1
    B:2
    B:3
        C:4
```
Describes a the following tree:
![Output TEF Tree](https://i.ibb.co/Svfv8fK/Untitled-Diagram.png)
