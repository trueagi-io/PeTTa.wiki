Depends, act as compiler:

```
;Compiled function on file load:
(= (f) 42)

;Compile function on file load:
!(add-atom &self (= (f) 42))

;Compile function only when compile myfunc gets invoked:
(= (compilemyfunc)
   (add-atom &self (= (f) 42)))
```

Act as interpreter:

```
;Let's create a function that translates MeTTa code to Prolog goals and executes them (no clause assertion w. bytecode translaton)
(: myinterpreter (-> Expression %Undefined%))
(= (myinterpreter $code)
   (let $temp (println! ("Runtime-interpreting code" $code))
        (eval $code)))
   
!(myinterpreter (if (== 1 1) 42 43))
!(myinterpreter (if (== 1 2) 42 43))
```

Same translation pipeline translating from MeTTa to Prolog goals, but eval calls the resulting goals directly while add-atom of a function adds the function as translated clause which triggers compilation to bytecode.
