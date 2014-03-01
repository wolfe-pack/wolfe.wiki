Conceptually generating factor graphs happens in three stages

1. Converting the *sample space* into a set of nodes isomorphic to the sample space (for joint state of all nodes there is an element in the sample space, and vice versa)
2. Converting the *predicate/filter* to assignments and domain restrictions for nodes
3. Converting the *objective* to a set of factors

## Sample Space to Nodes

Each sample space expression can be considered as a tree of sub spaces. For each node/sub space in this tree we create a class of type `Structure`. Objects of this class store all nodes (recursively using other Structure instances if necessary) needed to represent values in the sub-space.  

We are considering the following types of spaces. 

### Atomic Iterables 

Consider a sample space
```scala
Seq(1,"A",'B)
```
