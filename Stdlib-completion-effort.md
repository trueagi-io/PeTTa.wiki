Copied from https://github.com/tezena/PeTTa-and-MeTTa-comparisons/blob/main/README.md, thank you [@tezena](https://github.com/tezena) and [@hal-29](https://github.com/hal-29)

There will be fast iteration in the coming days to complete and correct Stdlib.

## MeTTa vs PeTTa interpreter comparison and observations

No |              Test Case               |  H-E  | PeTTa |  Observations   
---|--------------------------------------|---------|-------|----
1  | `!(bind! A B)`                       | ✅      | ❌    | Not implemented
2  | `!(union-atom (1 2) (3 4))`          | ✅      | ✅    | Works on both
3  | `!(cons-atom 0 (1 2 3))`             | ✅      | ✅    | Works on both
4  | `!(intersection-atom (1 2) (3 4))`   | ✅      | ✅    | Works on both
5  | `!(car-atom (1 2 3))`                | ✅      | ✅    | Works on both
6  | `!(cdr-atom (1 2 3))`                | ✅      | ✅    | Works on both
7  | `!(superpose (1 2 3))`               | ✅      | ✅    | Works on both
8  | `!(collapse (superpose(1 2 3)))`     | ✅      | ✅    | Works on both
9  | `!(index-atom (1 2 3) 1)`            | ✅      | ✅    | Works on both

## Extended built-ins coverage

Below are additional built-ins tested from the MeTTa stdlib pages. Each row shows whether it worked under MeTTa and PeTTa in this workspace, plus a brief note. Tests live alongside this document as `.metta` files named `tests_*.metta`.

### Equality and Reduction

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
11 | `(= (add 1 2) 3)` | ✅ | ✅ | Works on both
12 | `!(id 5)` | ✅ | ✅ | Works on both
13 | `!(=alpha (Father $X) (Father $Y))` | ✅ | ✅ | Works on both
14 | `!(=alpha (Father $X) (Son $X))` | ✅ | ✅ | Works on both
15 | `!(assertEqual (+ 1 2) (- 6 3))` | ✅ | ⚠️ | Ad-hoc assert-variants with specialized conditions not planned, use `(= (assertEqual $A $B) (assert (== $A $B)))` if needed.
16 | `!(assertAlphaEqual (+ $x $y) (+ $a $b))` | ✅ | ⚠️ | Ad-hoc assert-variants with specialized conditions not planned, use `(= (assertAlphaEqual $A $B) (assert (=alpha $A $B)))` if needed.
17 | `!(assertEqualToResult (+ 1 2) 3)` | ✅ | ❌ | Ad-hoc assert-variants with specialized conditions not planned, MeTTa implementation anyone?
18 | `!(assertAlphaEqualToResult (adder) ($y))` with `(= (adder) $x)` | ✅ | ❌ | Ad-hoc assert-variants with specialized conditions not planned, MeTTa implementation anyone?

### Error Handling

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
19 | `!(Error (add "a" 2) BadType)` | ✅ | ✅ | Works in both, but for an expression to return an error instead of returning (empty) it must use catch, e.g. `(catch (+ a 2))`.
20 | `!(if-error (Error 5 BadType) "Error!" "No error")` | ⚠️ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (if-error $X $A $B) (if (== (car-atom $X) Error) $A $B))` if needed.
21 | `!(return-on-error (Error 5 BadType) 6)` | ⚠️ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (return-on-error $result $B) (if-error $result $result $B))` if needed.

### Evaluation Control

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
22 | `!(function (return 5))` | ✅ | ❌ | Not planned
23 | `!(eval (double 5))` with `(= (double $x) (+ $x $x))` | ✅ | ✅ | Works in both
24 | `!(evalc (+ 5 5) &self)` | ✅ | ❌ | Not planned
25 | `!(chain (+ 2 3) $x (* $x 2))` | ✅ | ✅ | Works in both
26 | `!(for-each-in-atom (1 3 5 62 2 5) println!)` | ✅ | ⚠️ | Ad-hoc map variants not planned, use `(= (for-each-in-atom $L $f) (map-flat $L $f))` if needed.

### Mathematical Operations

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
27 | `!(pow-math 2 3)` | ✅ | ✅ | Works on both
28 | `!(sqrt-math 9)` | ✅ | ✅ | Works on both
29 | `!(abs-math -5)` | ✅ | ✅ | Works on both
30 | `!(log-math 10 100)` | ✅ | ✅ | Works on both
31 | `!(trunc-math 5.6)` | ✅ | ✅ | Works on both
32 | `!(ceil-math 5.2)` | ✅ | ✅ | Works on both
33 | `!(floor-math 5.8)` | ✅ | ✅ | Works on both
34 | `!(round-math 5.4)` | ✅ | ✅ | Works on both
35 | `!(round-math 5.6)` | ✅ | ✅ | Works on both
36 | `!(sin-math 0)` | ✅ | ✅ | Works on both
37 | `!(asin-math 0)` | ✅ | ✅ | Works on both
38 | `!(cos-math 0)` | ✅ | ✅ | Works on both
39 | `!(acos-math 1)` | ✅ | ✅ | Works on both
40 | `!(tan-math 0)` | ✅ | ✅ | Works on both
41 | `!(atan-math 0)` | ✅ | ✅ | Works on both
42 | `!(isnan-math 0.0)` | ✅ | ✅ | Works on both
43 | `!(isinf-math 0.0)` | ✅ | ✅ | Works on both
44 | `!(min-atom (2 6 7 4 9 3))` | ✅ | ✅ | Works on both
45 | `!(max-atom (2 6 7 4 9 3))` | ✅ | ✅ | Works on both

### Non-deterministic Computation

No | Test Case | MeTTa | PeTTa | Observations
---|-----------|-------|-------|-------------
48 | `!(superpose (A B C))` | ✅ | ✅ | Works on both
49 | `!(collapse (superpose (A B C)))` | ✅ | ✅ | Works on both


### Type System

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
52 | `!(is-function (-> Atom Atom))` | ✅ | ✅ | Works on both
53 | `!(is-function Atom)` | ✅ | ✅ | Works on both
54 | `!(type-cast A type1 &self)` with `(: type1 Type)` | ✅ | ❌ | Not implemented
55 | `!(type-cast 1 type1 &self)` | ✅ | ❌ | Not implemented
56 | `!(match-types Atom Atom "Matched!" "Didn't match")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (match-types $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
57 | `!(match-types Atom Number "Matched!" "Didn't match")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (match-types $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
58 | `!(first-from-pair (A B))` | ✅ | ✅ | Works on both
59 | `!(second-from-pair (A B))` | ❌ | ✅ | Works only in PeTTa
60 | `!(match-type-or True Number Bool)` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (match-type-or $value $type1 $type2) (match-types $type1 $type2 True $value))`

### List Manipulation

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
61 | `!(foldl-atom (1 2 3 4) 0 $acc $x (+ $acc $x))` |   ✅ | ⚠️ | Fold variants work with functions in PeTTa
62 | `!(map-atom (1 2 3) $x (+ $x 1))` |✅| ⚠️ | Map variants work with functions in PeTTa
63 | `!(filter-atom (1 2 3 4 5) $x (> $x 3))` | ✅| ⚠️ | Filter variants work with functions in PeTTa

### Atomspace Interaction

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
64 | `!(add-reduct &self (= (add) (+ 1 3)))` | ✅ | ❌ | Not implemented
65 | `!(add-atom &self (= (add) (+ 1 3)))` | ✅ | ✅ | Works on both
66 | `!(get-type 1)` | ✅ | ✅ | Works in both
67 | `(: a A)` then `!(get-type-space &self a)` | ✅ | ❌ | Not implemented
68 | `!(get-metatype True)` | ✅ | ✅ | Grounded in MeTTa; `(Grounded)` in PeTTa
69 | `!(get-metatype (a b))` | ✅ | ✅ | Expression
70 | `!(if-equal 1 1 "Equal" "Not Equal")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditions not planned, use `(= (if-equal $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
71 | `!(new-space)` | ✅ | ⚠️ | Returns new space ref in MeTTa; PeTTa unevaluated yet new spaces can be manipulated nevertheless
72 | `!(bind! state (new-state rest))` | ✅ | ⚠️ | so far implemented in MeTTa in ./examples/states.metta
73 | `!(change-state! state active)` then `!(get-state state)` | ✅ | ⚠️ | so far implemented in MeTTa in ./examples/states.metta
74 | `!(get-atoms &self)` | ✅ | ✅ | Works on both
75 | `!(match &self (= (add) (+ $x $y)) $x)` | ✅ | ✅ | Works on both

### Quoting

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
76 | `!(quote (+ 1 2))` | ✅ | ✅ | MeTTa returns quoted form; PeTTa also
77 | `!(unquote (quote (+ 1 2)))` | ✅ | ❌ | Works only in H-E. But why not just eval as Lisps do?
77 | `!(eval (quote (+ 1 2)))` | ❌ | ✅ | Works only in PeTTa
78 | `!(noreduce-eq (+ 1 2) (+ 1 2))` | ✅ | ⚠️ | Ad-hoc equalities not planned, just use `(== (quote (+ 1 2)) (quote (+ 1 2)))`
79 | `!(noreduce-eq (+ 1 2) 3)` | ✅ | ⚠️ | Ad-hoc equalities not planned, just use `(== (quote (+ 1 2)) (quote 3))`

### Set Operations

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
80 | `!(unique (superpose (a b c d d)))` | ✅ | ⚠️ | Currently incompatible, use `!(superpose ((unique-atom (collapse (superpose (a b c d d))))))`
81 | `!(union (superpose (a b b c)) (superpose (b c c d)))` | ✅ | ⚠️ | Currently incompatible, use `(superpose ((union-atom (collapse (superpose (a b b c))) (collapse (superpose (b c c d))))))`
82 | `!(intersection (superpose (a b c c)) (superpose (b c c c d)))` | ✅ | ⚠️ | Currently incompatible, use `(superpose ((intersection-atom (collapse (superpose (a b c c))) (collapse (superpose (b c c c d))))))`
83 | `!(subtraction (superpose (a b b c)) (superpose (b c c d)))` | ✅ | ⚠️ | Currently incompatible, use `!(superpose ((subtraction-atom (collapse (superpose (a b b c))) (collapse (superpose (b c c d))))))`
84 | `!(unique-atom (a b c d d))` | ✅ | ✅ | Works on both
85 | `!(union-atom (a b b c) (b c c d))` | ✅ | ✅ | Works on both
86 | `!(intersection-atom (a b c c) (b c c c d))` | ✅ | ✅ | Works on both
87 | `!(subtraction-atom (a b b c) (b c c d))` | ✅ | ✅ | Works on both
