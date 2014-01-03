## val a = 1
Phase: parser
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: namer
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: packageobjects
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: typer
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: patmat
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: superaccessors
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: extmethods
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: pickler
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: refchecks
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: selectiveanf

Phase: selectivecps

Phase: uncurry
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(ThisType(scala), scala.Int, List())
[4] ThisType(TestObject)

Phase: tailcalls
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: specialize
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: explicitouter
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: erasure
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: posterasure
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: lazyvals
ValDef[1](Modifiers(PRIVATE | LOCAL), newTermName("a "), TypeTree[2](), Literal[3](Constant(1)))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] ConstantType(Constant(1))
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[4](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[4] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())

Phase: lambdalift
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: constructors
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: flatten
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: mixin
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: cleanup
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: icode
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: inliner
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: inlineExceptionHandlers
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: closelim
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))

Phase: dce
DefDef[1](Modifiers(METHOD | STABLE | ACCESSOR), newTermName("a"), List(), List(List()), TypeTree[2](), Select[2](This[3](newTypeName("TestObject")), newTermName("a ")))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
DefDef[1](Modifiers(), nme.CONSTRUCTOR, List(), List(List()), TypeTree[4](), Block[5](List(Apply[6](Select[7](Super[6](This[3](newTypeName("TestObject")), tpnme.EMPTY), nme.CONSTRUCTOR), List()), Assign[5](Select[2](This[3](newTypeName("TestObject")), newTermName("a ")), Literal[8](Constant(1)))), Literal[5](Constant(()))))
[1] NoType
[2] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Int, List())
[3] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), <empty>, List()), TestObject, List())
[4] TypeRef(ThisType(<empty>), TestObject, List())
[5] TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), scala, List()), scala.Unit, List())
[6] TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List())
[7] MethodType(List(), TypeRef(TypeRef(TypeRef(TypeRef(NoPrefix, <root>, List()), java, List()), java.lang, List()), java.lang.Object, List()))
[8] ConstantType(Constant(1))
