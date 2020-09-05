Welcome to the metaprl wiki!

# Progress on porting

with OCaml 4.11 and CamlP5 8.00-alpha

### DONE
* figure out how to use `omake`.
* start work on github source instead of old svn version
* fix macro preprocessor on CamlP5
* custom `ocamldep` already works


### WIP

1. install perl or revise on how to create camlp5 executable
2. try fix `libmojave` using files from omake, the C files have extra trouble building on macOS
3. MetaPRL parser.

### TODO


* refiner
* test document tool set. latex stuff, etc.
* maybe need to redesign the editor interface. first get the command line (HOL98 style interface) work.

# CamlP5 API

The 8.00-alpha API is undocumented, however syntax changes can be referred in https://github.com/camlp5/camlp5/blob/master/test/quot_r.ml