# Why there's a `printf` in libmojave?

Why not just use `Format` from OCaml?

As the time of writing, in 2004, the implementation of Lm_rformat is a lot superior then the available from OCaml (according to the CVS log). For now it has been catch up by `Format`. Well, at least the two interface is not very compatible, so I still leave the rformat in libmojave, but rewrite to use the GADT format data type interface from OCaml.

The old `Obj.magic` based `printf` is available as https://github.com/owo-lang/libmojave/releases/tag/v0.9.7

# Why there's a `big_num` in libmojave?

 TODO