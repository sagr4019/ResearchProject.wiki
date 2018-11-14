# General
Each node of the AST is converted into a vector: `[ID, Type, Value, Child 0, Child 1, Child 2]`.
ID represents a unique ID assigned to every node. Zero is not used as ID, as it is used to encode a non-existing child node. The type determines what kind of node is represented (assignment, loop, etc.). Value encodes the variable names as integer for variables (first variable is 1, second 2,...) or the value of an integer. The "left", "right", "condition" and all other child nodes are represented by the ID of the child node, with a node of having a maximum of three child nodes.
The tree is then turned into a vector by traversing it preorder (Root, Left, Right).

# Advantages

- Captures AST structure & information
- Relative simple setup

# Example
Types: Assign (0), Var (1), Add (2), Int (3)

```
{
  "Kind" : "Assign",
  "Left" : { "Kind" : "Var", "Name" : "a" },
  "Right" : { 
    "Kind" : "Add",
    "Left" : { "Kind" : "Var", "Name" : "b" },
    "Right" : { "Kind" : "Int", "Value" : "2" }
  }
}

[
  [1, 0, 0, 2, 3, 0] #assign
  [2, 1, 1, 0, 0, 0] #a
  [3, 2, 0, 4, 5, 0] #add
  [4, 1, 2, 0, 0, 0] #b
  [5, 3, 2, 0, 0, 0] #2
]
```