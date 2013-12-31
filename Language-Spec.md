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
- *boolean*: and, or, neg, =>
- *set*: union, intersect, size, \
- e_ or _1_ or |1 (one-hot vector)
- if-else
- set: List -> Set
- ,: List x T -> List
- ,: T x T -> List[T]
- ,: Set X Set -> Set
- I: Bool -> Double
- filter (or suchthat): TermSet X -> Bool -> TermSet

### Derived Constants
- min, max, logZ, sample
- map, reduce, filter
- "learn"
- sum, prod
- set_diff
- switch/case
- <=> (or ===)
- <~~~ is same as e(_)*I(_)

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

### MLN Example
```scala
val persons = set('Anna, 'Bob)

val smokes = isa persons -> bools
val cancer = isa persons -> bools
val friends = isa (persons, persons) -> bools

val weights = isa vectors

val model = {
  val f1 = sum(persons, p => e('smokingIsBad)*I(smokes(p) |=> cancer(p))))
  val f2 = sum((persons,persons), (p1, p2) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))))
  (smokes, cancer, friends, weights) -> (f1 + f2) dot weights
}
```

with reusable terms:
```scala
val persons = set('Anna, 'Bob)

val smokes = isa persons -> bools
val cancer = isa persons -> bools
val friends = isa (persons,persons) -> bools
val weights = isa vectors

val f1 = (smokes, cancer) -> sum(persons, p => e('smokingIsBad)*I(smokes(p) |=> cancer(p))))

val f2 = (smokes, friends) -> sum((persons,persons), (p1, p2) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))))

val model = (smokes, cancer, friends, weights) -> (f1(smokes,cancer) + f2(smokes,friends)) dot weights

val best = argmax model | weights <- (0.1, 0.3)
```

### Scala version
```scala
val persons = set('Anna, 'Bob)

type Smokes = persons -> bools
type Cancer = persons -> bools
type Friends = (persons,persons) -> bools
type Weights = vectors

def f1(s: Smokes, c: Cancer) suchthat (s(_) == c(_)) = sum(persons, p => e('smokingIsBad)*I(s(p) |=> c(p))))

def f2 = (smokes, friends) -> sum((persons,persons), (p1, p2) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))))

val model = (smokes, cancer, friends, weights) -> (f1(smokes,cancer) + f2(smokes,friends)) dot weights

val best = argmax model | weights <- (0.1, 0.3)
```

### Ideal Infix version (Haskell?)
```haskell
persons = set('Anna, 'Bob)
S = persons -> bools
C = persons -> bools
F = (persons, persons) -> bools
param smokes : S
param cancer : C
param friends : F
param weights : vectors

fun pred(p:persons, smokes, cancer) = e('smokingIsBad)*I(smokes(p) |=> cancer(p))
fun f1 = sum (p: persons) => e('smokingIsBad)*I(smokes(p) |=> cancer(p))
fun f1p = sum (p: persons) => pred(p, _, _)

fun f2(smokes, friends) = {
  sum (p1: persons, p2: persons) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))
}

fun model = (f1 + f2) dot weights

fun model2(smokes, cancer, friends, weights) = (f1(_, _) + f2(smokes, _)) dot weights

fun conditioned = model | weights <- (0.1, 0.3)

best = argmax conditioned @bruteForceMax
```
### Chunking Example
