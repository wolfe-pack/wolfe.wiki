Conceptually generating factor graphs happens in three stages

1. Converting the *sample space* into a set of nodes isomorphic to the sample space (for joint state of all nodes there is an element in the sample space, and vice versa)
2. Converting the *predicate/filter* to assignments and domain restrictions for nodes
3. Converting the *objective* to a set of factors

## Sample Space to Nodes

Each sample space expression can be considered as a tree of sub spaces. For each node/sub space in this tree we create a class of type `Structure`. Objects of this class store all nodes (recursively using other Structure instances if necessary) needed to represent values in the sub-space. 

```scala
/**
 * A structure is a collection of MPGraph nodes whose assignments correspond to values of type `T`.
 * @tparam T the type of the values this structure can generate.
 */
trait Structure[+T] {
  /**
   * @return all nodes in this structure (including nodes of substructures)
   */
  def nodes(): Iterator[MPGraph.Node]
  /**
   * @return the value that the current assignment to all nodes is representing.
   */
  def value(): T
  /**
   * Sets all nodes to their argmax belief. todo: this could be generically implemented using nodes().
   */
  def setToArgmax()
  /**
   * resets the state of all nodes.
   */
  def resetSetting()
  /**
   * @return is there a next state that the structure can take on or have we iterated over all its states.
   */
  def hasNextSetting: Boolean
  /**
   * set the structure to its next state by changing one or more of its nodes assignments.
   */
  def nextSetting()
}

``` 

We are considering the following types of spaces. 

### Atomic Iterables 

Consider a sample space
```scala
Seq(1,2,3)
```
Roughly speaking, this sample space is mapped to the Structure class
```scala
final class AtomicStructure extends Structure[Int] {

}
```

