## AI libraries

- [**lib_pln**](https://github.com/trueagi-io/PLN): PLN implementation running on PeTTa. See [Smokes.metta](https://github.com/trueagi-io/PLN/blob/main/examples/Smokes.metta) for usage examples.

- **lib_nars**: Basic NAL1-6 NARS implementation.

- **lib_llm**: OpenAI API for programmatic GPT usage in MeTTa. Example: [llm_cities.metta](https://github.com/trueagi-io/PeTTa/blob/main/examples/llm_cities.metta)

- [lib_localvlm](https://github.com/patham9/petta_lib_localvlm): library for LLM/VLM interaction with self-hosted models and embedding vector calculation, compatible with the scalable storage&retrieval via FAISS. See [localvlm_example.metta](https://github.com/patham9/petta_lib_localvlm/blob/main/localvlm_example.metta) for usage examples.

- [lib_vibespace](https://github.com/patham9/petta_lib_vibespace): library allowing a LLM to see the atom space content and have MeTTa code specified as natural language prompts which are executed at program execution time. See [vibespace_example.metta](https://github.com/patham9/petta_lib_vibespace/blob/main/vibespace_example.metta) for usage examples.

## Extensions libraries

This is a growing set of libraries one can import via `git-import!`:

- [lib_snapshot](https://github.com/patham9/petta_lib_snapshot): this library snapshots intermediate program states to disk for later resume with a new swipl process instance. See [snapshot-example](https://github.com/patham9/petta_lib_snapshot/blob/main/snapshot_example.metta) for usage examples.

- [petta_lib_logger](https://github.com/ngeiswei/petta_lib_logger): logger library for PeTTa to log timestamped messages into a file at various log levels. See [logger_example.metta](https://github.com/ngeiswei/petta_lib_logger/blob/main/logger_example.metta) for usage examples.

- [petta_lib_easypy](https://github.com/patham9/petta_lib_easypy): python import library which differently than `import!` that requires `py-call` after Python import, creates wrapper functions, that way the Python functions can be called directly from MeTTa as if they were MeTTa code. See [easypy_example.metta](https://github.com/patham9/petta_lib_easypy/blob/main/easypy_example.metta) for usage.

- [MeTTa-Library-Pack](https://github.com/MesTTo/MeTTa-Library-Pack): very large library from [MesTTo](https://github.com/MesTTo) including string manipulation, graph, space, network management and much more.  Note that it is only partially compatible with [PeTTa](https://github.com/trueagi-io/PeTTa) and may ideally require [TSMeTTa](https://github.com/MesTTo/TSMeTTa).

## Atom Space extensions

If you need atom spaces with different algorithmic properties:

- [**faiss_ffi:**](https://github.com/patham9/faiss_ffi) Atom-tagged vector spaces: [FAISS spaces setup](https://github.com/trueagi-io/PeTTa/wiki/FAISS-spaces)

- [**mork_ffi:**](https://github.com/patham9/mork_ffi) Pathmap-based atom spaces: [MORK spaces setup](https://github.com/trueagi-io/PeTTa/wiki/MORK-spaces)

## Core libraries

- **lib_builtin_types:** Type information for all core functions

- **lib_datastructures:** Commonly used data structures

- **lib_import:** Scalable import mechanisms and package management

- **lib_spaces:** Convenience functions for Atom Space interaction

- **lib_combinatorics:** Combinatorial constructs and generators

- **lib_he:** Compatibility layer for Hyperon-Experimental code

## Personalized libraries

- **lib_patrick:** General function composition, as-pattern, and loops constructs.

- **lib_roman:**: Rich Higher-Order Function library.