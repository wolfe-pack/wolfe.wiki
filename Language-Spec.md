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
- <=>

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

val model = lambda {
  val smokes = isa persons -> bools
  val cancer = isa persons -> bools
  val friends = isa (persons, persons) -> bools

  val weights = isa vectors

  val f1 = sum(persons, p => e('smokingIsBad)*I(smokes(p) |=> cancer(p))))
  val f2 = sum((persons,persons), (p1, p2) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))))
  (smokes, cancer, friends, weights) -> (f1 + f2) dot weights
}
```

with reusable terms:
```Scala
val persons = set('Anna, 'Bob)

val f1 = lambda {
  val smokes = isa persons -> bools
  val cancer = isa persons -> bools
  (smokes, cancer) -> sum(persons, p => e('smokingIsBad)*I(smokes(p) |=> cancer(p))))
}

val f2 = lambda {
  val smokes = isa persons -> bools
  val friends = isa (persons,persons) -> bools
  (smokes, friends) -> sum((persons,persons), (p1, p2) => e('peerPressure)*I(friends(p1, p2) |=> (smokes(p1) <=> smokes(p2)))))
}

val model = lambda {
  val smokes = isa persons -> bools
  val cancer = isa persons -> bools
  val friends = isa (persons, persons) -> bools

  val weights = isa vectors
  (smokes, cancer, friends, weights) -> (f1(smokes,cancer) + f2(smokes,friends)) dot weights
}
```


### Chunking Example
