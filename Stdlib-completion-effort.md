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
12 | `!(id 5)` | ✅ | ✅ | Both return 5
13 | `!(=alpha (Father $X) (Father $Y))` | ✅ | ✅ | Both return True
14 | `!(=alpha (Father $X) (Son $X))` | ✅ | ✅ | Both return False
15 | `!(assertEqual (+ 1 2) (- 6 3))` | ✅ | ✅ | Passes in both
16 | `!(assertAlphaEqual (+ $x $y) (+ $a $b))` | ✅ | ❌ | Not implemented
17 | `!(assertEqualToResult (+ 1 2) 3)` | ✅ | ❌ | Not implemented
18 | `!(assertAlphaEqualToResult (adder) ($y))` with `(= (adder) $x)` | ✅ | ❌ | Not implemented

Notes: Intentionally failing variants of the assertions terminate both interpreters early, so they’re placed at the end of the test file.

### Error Handling

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
19 | `!(Error (add "a" 2) BadType)` | ✅ | ❌ | Not planned
20 | `!(if-error (Error 5 BadType) "Error!" "No error")` | ⚠️ | ❌ | Not planned
21 | `!(return-on-error (Error 5 BadType) 6)` | ⚠️ | ❌ | Not planned

### Evaluation Control

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
22 | `!(function (return 5))` | ✅ | ❌ | Not planned
23 | `!(eval (double 5))` with `(= (double $x) (+ $x $x))` | ✅ | ✅ | Works in both
24 | `!(evalc (+ 5 5) &self)` | ✅ | ❌ | Not planned
25 | `!(chain (+ 2 3) $x (* $x 2))` | ✅ | ✅ | Works in both
26 | `!(for-each-in-atom (1 3 5 62 2 5) print-each)` | ✅ | ❌ | Not implemented

### Mathematical Operations

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
27 | `!(pow-math 2 3)` | ✅ | ✅ | MeTTa 8.0
28 | `!(sqrt-math 9)` | ✅ | ✅ | MeTTa 3.0
29 | `!(abs-math -5)` | ✅ | ✅ | MeTTa 5
30 | `!(log-math 10 100)` | ✅ | ✅ | MeTTa 2.0
31 | `!(trunc-math 5.6)` | ✅ | ✅ | MeTTa 5.0
32 | `!(ceil-math 5.2)` | ✅ | ✅ | MeTTa 6.0
33 | `!(floor-math 5.8)` | ✅ | ✅ | MeTTa 5.0
34 | `!(round-math 5.4)` | ✅ | ✅ | MeTTa 5.0
35 | `!(round-math 5.6)` | ✅ | ✅ | MeTTa 6.0
36 | `!(sin-math 0)` | ✅ | ✅ | MeTTa 0.0
37 | `!(asin-math 0)` | ✅ | ✅ | MeTTa 0.0
38 | `!(cos-math 0)` | ✅ | ✅ | MeTTa 1.0
39 | `!(acos-math 1)` | ✅ | ✅ | MeTTa 0.0
40 | `!(tan-math 0)` | ✅ | ✅ | MeTTa 0.0
41 | `!(atan-math 0)` | ✅ | ✅ | MeTTa 0.0
42 | `!(isnan-math 0.0)` | ✅ | ✅ | MeTTa False
43 | `!(isinf-math 0.0)` | ✅ | ✅ | MeTTa False
44 | `!(min-atom (2 6 7 4 9 3))` | ✅ | ✅ | MeTTa 2.0
45 | `!(max-atom (2 6 7 4 9 3))` | ✅ | ✅ | MeTTa 9.0

### Non-deterministic Computation

No | Test Case | MeTTa | PeTTa | Observations
---|-----------|-------|-------|-------------
48 | `!(superpose (A B C))` | ✅ | ✅ | MeTTa returns nondet A,B,C; PeTTa prints `A B C`
49 | `!(collapse (superpose (A B C)))` | ✅ | ✅ | MeTTa `(A B C)`; PeTTa `((A B C))`


### Type System

No | Test Case | H-E | PeTTa | Observations
---|-----------|-------|-------|-------------
52 | `!(is-function (-> Atom Atom))` | ✅ | ✅ | Works in both
53 | `!(is-function Atom)` | ✅ | ✅ | Works in both
54 | `!(type-cast A type1 &self)` with `(: type1 Type)` | ✅ | ❌ | Not implemented
55 | `!(type-cast 1 type1 &self)` | ✅ | ❌ | Not implemented
56 | `!(match-types Atom Atom "Matched!" "Didn't match")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditons not planned, use `(= (match-types $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
57 | `!(match-types Atom Number "Matched!" "Didn't match")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditons not planned, use `(= (match-types $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
58 | `!(first-from-pair (A B))` | ✅ | ✅ | Works in both
59 | `!(second-from-pair (A B))` | ❌ | ✅ | Works only in PeTTa
60 | `!(match-type-or True Number Bool)` | ✅ | ❌ | Not implemented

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
65 | `!(add-atom &self (= (add) (+ 1 3)))` | ✅ | ✅ | Works in both
66 | `!(get-type 1)` | ✅ | ✅ | Works in both
67 | `(: a A)` then `!(get-type-space &self a)` | ✅ | ❌ | Not implemented
68 | `!(get-metatype True)` | ✅ | ✅ | Grounded in MeTTa; `(Grounded)` in PeTTa
69 | `!(get-metatype (a b))` | ✅ | ✅ | Expression
70 | `!(if-equal 1 1 "Equal" "Not Equal")` | ✅ | ⚠️ | Ad-hoc if-variants with specialized conditons not planned, use `(= (if-equal $A $B $Then $Else) (if (== $A $B) $Then $Else))` if needed.
71 | `!(new-space)` | ✅ | ✅ | Returns new space ref in MeTTa; PeTTa unevaluated yet new spaces can be manipulated nevertheless
72 | `!(bind! state (new-state rest))` | ✅ | ✅ | so far implemented in MeTTa in ./examples/states.metta
73 | `!(change-state! state active)` then `!(get-state state)` | ✅ | ✅ | so far implemented in MeTTa in ./examples/states.metta
74 | `!(get-atoms &self)` | ✅ | ✅ | MeTTa lists atoms; PeTTa too
75 | `!(match &self (= (add) (+ $x $y)) $x)` | ✅ | ✅ | MeTTa returns `1, 4`; PeTTa prints `1 1 4`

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
80 | `!(unique (superpose (a b c d d)))` | ✅ | ❌ | Currently incompatible
81 | `!(union (superpose (a b b c)) (superpose (b c c d)))` | ✅ | ❌ | Currently incompatible
82 | `!(intersection (superpose (a b c c)) (superpose (b c c c d)))` | ✅ | ❌ | Currently incompatible
83 | `!(subtraction (superpose (a b b c)) (superpose (b c c d)))` | ✅ | ❌ | Currently incompatible
84 | `!(unique-atom (a b c d d))` | ✅ | ✅ | Works on both
85 | `!(union-atom (a b b c) (b c c d))` | ✅ | ✅ | Works on both
86 | `!(intersection-atom (a b c c) (b c c c d))` | ✅ | ✅ | Works on both
87 | `!(subtraction-atom (a b b c) (b c c d))` | ✅ | ✅ | Works on both
