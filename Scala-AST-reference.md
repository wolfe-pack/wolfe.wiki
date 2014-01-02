### General notes

- Nearly all AST class ```X``` is really ```global.X```.
- Classes prefixed with the name ```TypeName``` are in ```Names```?


### Types

- ```String``` becomes ```Ident(String)```
- ```Set[String]``` becomes ```AppliedTypeTree(tpt = Ident(TypeName_R("Set")), args
  = List(Ident(TypeName_S("String"))))```
- ```Map[String, Int]``` becomes ```AppliedTypeTree(tpt =  Ident(TypeName_R("Map")), args = List(Ident(TypeName_S("String")), Ident(TypeName_S("Int"))))````
