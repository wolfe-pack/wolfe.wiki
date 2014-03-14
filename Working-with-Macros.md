### Debugging macros in Intellij 

If you want to (a) see the source code a macro expands to, and (b) debug the macro code (not the generated code though), you can create a new Run configuration with the following setup:

* Main Class: scala.tools.nsc.Main
* VM Options: -Dscala.usejavacp=true 
* Program Arguments: -Ymacro-debug-lite -cp $Classpath$ src/test/scala/scalapplcodefest/macros/TestIris.scala 

$Classpath$ is itself an Intellij macro for the classpath of the current project. 

### Running code with macros in Intellij

When you want to test the macro you need to put your code in the test tree. This is required because it macros need to be compiled in a different run than the code that uses the macro. Note that this is not necessary in client code that depends on the wolfe library.

When you made changes to the macro implementation, but not to your test file that uses the macro, intellij won't recompile. I usually just make a small trivial change to the test file to ensure recompilation happens. 

### Unit Tests with Macros

It's a little difficult to test smaller unit of code within the macro code, as this code needs a macro context to work. There are two options

* Implement smaller macros that return sub-results of the macro process, and then test these. One example is in `InlinerSpecs`.
* Use the reflection `Toolbox` to get a universe and other helpers, and write code such that it only depends on the universe, not on a macro context (which also has a universe).  
