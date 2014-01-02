Every AST type ```X``` is really ```global.X```.

### Types

- ```String``` becomes ```Ident(String)```
- ```Set[String]``` becomes ```AppliedTypeTree(tpt = Ident(Set), args
  = List(Ident(String)))```
- ```Map[String, Int]``` becomes ```AppliedTypeTree(tpt =
  Ident(Map), args = List(Ident(String), Ident(Int)))```
