https://wasm.swi-prolog.org/wasm/swipl-bundle.js

Code to run:
```
cd /PeTTa/src
cat *.pl > PETTA
echo "metta(I) :- process_metta_string(I,O), swrite(O,S), format("Result: ~w~n",[S])." >> PETTA
```
