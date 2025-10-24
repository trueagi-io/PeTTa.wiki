At the heart of performant code execution lies the ability to map efficiently written MeTTa code to efficient Prolog code.

Let's consider the following tail-recursive fibonacci:

```
(= (fib $n) (fib $n 0 1))
(= (fib $n $a $b)
   (if (== $n 0)
       $a
       (fib (- $n 1) $b (+ $a $b))))
```

which gets translated to

```
fib(A, B) :- fib(A, 0, 1, B).
fib(A, B, C, D) :-
    (   ==(A, 0, true)
    ->  D=B
    ;   -(A, 1, E),
        +(B, C, F),
        fib(E, C, F, D)
    ).
```

From the generated code we see that the fib predicate is invoked at the end of the body of the `fib(A, B, C, D)` definition, leading to an efficient tail-recursive call that gets optimized. The direct mapping to a predicate call is possible because when translator gets to translate the recursive call, fib is already known to be a function from previously processing the function header. Hence with this version `!(fib 100000)` takes about 170ms on M4 processor.

However what if the compiler would not yet know that `fib` is a function when the call is made.
Three options arise from this:

~~1. Just always assume it to be a function call (**call**), generating a predicate invocation. This won't work as we want to build lists too, e.g. `(justdata 42)` should evaluate to itself in MeTTa rather than generating an error.~~

~~2. Always assume it to be data/list (**quote**). Nope, we want to be able to call functions.~~

~~3. **Evaluate MeTTa code at runtime** (**eval**): For each expression invoke translator and execute the generated Prolog goals. This would essentially turn PeTTa into a code interpreter, which is significantly slower than when translating the code first to Prolog, then asserting it (leading to bytecode compilation).~~

3. **Dynamic dispatch (**reduce**):** Always Generate a dynamic dispatch which checks whether the first argument is a function, if yes call it, if not leave it as a list. Then, in case the fib function gets added later, the code will automatically switch to function call when invoked rather than leaving-it-as-list. However, then every predicate call performs a dynamic dispatch, which is slow (at least by a factor of 2-4 in examples like https://github.com/patham9/PeTTa/blob/main/examples/fib.metta ) yet still significantly faster than an interpreter.

3. **Dynamic dispatch unless function:** If it is known to be a function, generate a predicate invocation, else generate a dynamic dispatch. This covers making function calling fast if they are added in the dependency order. However, it means all list construction still uses dynamic dispatch, which can still be slow. For instance structure-heavy examples like https://github.com/patham9/PeTTa/blob/main/examples/tilepuzzle.metta are 100 times slower when dynamic dispatch is invoked for list building.

2. **Smart dispatch**: If it is already known to be a function, generate a predicate invocation, if not leave it as data. Provide the user a `retranslate!(name)` function to `retranslate!(name)` the function if really desired and if adding in dependency order or providing forward declaration via `(= (myfunc) (empty))` is not an option. Also provide mechanisms to enforce call/eval/quote/reduce manually (even though it is only needed in corner cases, complex code like NARS and PLN implementations and Nil's backward chainer rely on zero invocation of it). This is the case PeTTa opted for, allowing MeTTa code to run speed-wise on-par like idiomatic Prolog code. However one case of dynamic dispatch is still necessary to ensure proper execution of known functions: when a caller calls a function in the first position e.g. `((f) 42)` since `f` might return a function by itself which then would need to be called with argument 42. That is the only rare case of dynamic dispatch that is left in PeTTa, and can be further reduced by checking type declaration for whether the output is guaranteed to be a function. Additionally in a further iteration `retranslate!` could be automatically invoked by tracking which atoms are at caller position within the declared functions, then triggering it when a function with that atom as name is added to the space. **Overall, smart dispatch is more complex, but it’s the mechanism that eliminates dynamic dispatch in most cases. At the same time, users rarely need to be aware of it, while benefiting from a significant speedup compared to the simpler “dynamic dispatch unless function” strategy.**



