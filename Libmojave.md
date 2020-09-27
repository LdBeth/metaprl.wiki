# Why there's a `printf` in libmojave?

Why not just use Format from OCaml?

As the time of writing, in 2004, the implementation of Lm_rformat is a lot superior then the available from OCaml. For now... Well, at least the two interface is not very compatible, I still leave the rformat in libmojave, but rewrite to use the GADT format data type interface from OCaml.