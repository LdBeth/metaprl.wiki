Welcome to the metaprl wiki!

# Progress on porting

with OCaml 4.11 and CamlP5 8.00-alpha

### DONE
* figure out how to use `omake`.
* start work on github source instead of old svn version
* fix macro preprocessor on CamlP5
* custom `ocamldep` already works
* generate macro preprocessor executable now works without patching CamlP5

### WIP

1. MetaPRL, OCaml parser. get to understand new CamlP5 API
2. `libmojave` shall no more be problematic
3. variabla compatibility issues

### TODO


* refiner
* test document tool set. latex stuff, etc.
* maybe need to redesign the editor interface. first get the command line (HOL98 style interface) work.

# CamlP5 API

The 8.00-alpha API is undocumented, however syntax changes can be referred in https://github.com/camlp5/camlp5/blob/master/test/quot_r.ml