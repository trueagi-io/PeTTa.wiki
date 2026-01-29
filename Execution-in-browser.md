It needs this .js file, invoke from a HTML file:

https://wasm.swi-prolog.org/wasm/swipl-bundle.js

The Prolog code to let the swipl bundle digest:
```
cd /PeTTa/src
cat *.pl > PETTA
echo "metta(I) :- process_metta_string(I,O), swrite(O,S), format("Result: ~w~n",[S])." >> PETTA
```

Then in Javascript: `Prolog.query('metta("YOUR_METTA_CODE").').once()`

## Bundle for v1.0.1:

[pettaweb_v1.0.1.zip](https://github.com/user-attachments/files/24924812/pettaweb_v1.0.1.zip)

Examples: 
- [PLN Tuffy](https://tinyurl.com/PLNInBrowser)

- [friends.metta](http://91.203.212.130/pettaweb/?code=(friend%20x%20a)%0A(friend%20x%20b)%0A(friend%20x%20c)%0A(friend%20x%20d)%0A(friend%20x%20e)%0A(friend%20x%20f)%0A!(get-atoms%20%26self)&run=true)
