Welcome to the metaprl wiki!

# Progress on porting

with OCaml 4.11 and CamlP5 <s>8.00-alpha</s> <s>7.12</s> 7.13 for 7.12 lacks `cmx` version of some files.

### DONE
* figure out how to use `omake`.
* start work on github source instead of old svn version
* fix macro preprocessor on CamlP5
* custom `ocamldep` already works
* generate macro preprocessor executable now works without patching CamlP5
* `libmojave` shall no more be problematic
* The shell interface is working now

### WIP

#### HIGH PIRO
1. various compatibility issues
2. check theories and parse issues
3. see what we can do to improver the browser interface
4. check refiner

#### LOW PIOR
1. Get to understand new CamlP5 API


### TODO

* test document tool set. latex stuff, etc.

# CamlP5 7.12

* `main/pcaml.cmx` and `main/reloc.cmx` needs to be copied to camlp5 install dir

# CamlP5 8.00 API

The 8.00-alpha API is undocumented, however syntax changes can be referred in https://github.com/camlp5/camlp5/blob/master/test/quot_r.ml