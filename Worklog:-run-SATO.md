# Build

```shell
⋊> opam var z3:version
4.8.14
⋊> opam var batteries:version
3.5.0
⋊> opam var ocaml:version
4.09.0
```

The commands are 

```shell
make sato
```

# Examples

```shell
./sato test/test-sources/natodefa-types/alias.natodefa
```

# Tests

```shell
make test

(* or *)
./_build/default/test/test.exe -list-test
./_build/default/test/test.exe 
```