- Constants: 1, +, "sameer"
- Variables: x, y
- Function Applications: f(x)
- Typed Lambda Expressions: \lambda x: T . f x
- Namespaces/Packages: nlp
- Directives: @chain
- Comments: //

Types can be expressions.

## Keywords
- val
- lambda/defun
- memberOf, isA, elemOf, in

## Constants

### Core Constants
- *arithematic*: +,-,dot,*,/,
- *optimization*: argmax
- *boolean*: and, or, neg
- *set*: union, intersect, size, \
- e_ or _1_ or |1 (one-hot vector)
- if-else
- set: List -> Set
- ,: List x T -> List
- ,: T x T -> List[T]
- ,: Set X Set -> Set
- I: Bool -> Double

### Derived Constants
- min, max, logZ, sample
- map, reduce, filter
- "learn"
- sum, prod
- set_diff
- switch/case

### Macros
- conditioning: m | x=x1, w=w1 is same as m(_,x1,w1)

## Data Types
- strings
- ints
- doubles
- bools
- vectors \in Any^\inf
- tuples
- sets
- lists
- symbols

## Example Program

```
val persons = set('Anna, 'Bob)

val smokes = isa persons -> bools
val cancer = isa persons -> bools
val friends = isa (persons, persons) -> bools

val weights = isa vectors

val f1 = sum(persons, p => unit(key('smokingIsBad), I(smokes(p) |=> cancer(p))))
```