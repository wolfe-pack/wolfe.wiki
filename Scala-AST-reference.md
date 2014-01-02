### General notes
   - Nearly all AST class ```X``` is really ```global.X```.
   - Classes prefixed with the name ```TypeName``` are in ```Names```?

### Types
   - ```String``` becomes ```Ident(name = TypeName_S("String"))```
   - ```Set[String]``` becomes ```AppliedTypeTree(tpt =
     Ident(TypeName_R("Set")), args = List(Ident(name = TypeName_S("String"))))```
   - ```Map[String, Int]``` becomes ```AppliedTypeTree(tpt =  Ident(name
     = TypeName_R("Map")), args = List(Ident(name =
     TypeName_S("String")), Ident(name = TypeName_S("Int"))))```

   - ```String => Int``` becomes
   ```
   AppliedTypeTree(tpt = Select(name =  TypeName_S("Function1")),
                   args = List(Ident(name = TypeName_R("String")),
                               Ident(name = TypeName_R("Int"))))
   ```
  - ```(Double, String) => Int``` becomes
   ```
   AppliedTypeTree(tpt = Select(name =  TypeName_S("Function2")),
                   args = List(Ident(name = TypeName_R("Double")),
                               Ident(name = TypeName_R("String")),
                               Ident(name = TypeName_R("Int"))))
   ```


### Creating new types
   - ```type Person = <some-type>``` becomes ```TypeDef(name =TypeName_R("Person"), rhs = <a tree that represents the right hand side>)```

The rhs tree above should be a Type tree as described in the section Types.

