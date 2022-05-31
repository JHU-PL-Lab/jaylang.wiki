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

# Example

```shell
./sato test/test-sources/natodefa-types/alias.natodefa
```

# Test

You can comment out `test/test.ml` line 8 `Test_ddpa.tests;` to just test SATO.

```shell
make test

(* or *)
./_build/default/test/test.exe -list-test
./_build/default/test/test.exe 
```

# Code (for workflow)

## Sato-main

`Sato.()` calls `Sato.run_generation` with mode `Type_checking | Test_generation`.

`Sato.run_generation` calls `Generator.generate_answers` with hook `generation_callback : Ans.t -> unit`.

## Answer-generation

`Generator.generate_answers` calls ``Generator.take_steps` to perform the step function. It's a step wrapper for `Symbolic-interpreter.Interpreter.step`

## Symbolic-interpreter

Noting `Symbolic-interpreter` doesn't depend on `Answer-generation`. Instead, SATO adds `Error` collections in `Symbolic-interpreter.Interpreter.step`.

In my patch, the `Error` is moved from `Odefa.Ast` to `Nat_odefa.Ast` (I forgot why I did this). However, both works.

In `interpreter.ml`, the rule handlers are extracted out into `(Interpreter.)rule_computations` from `(Interpreter.)lookup`.

In `rule_computations`, each rule handlers call `record_visited_clause`. For `Abort` rules, `record_abort_point` is called.

# Code (for multi-targets)

> `Sato.()` calls `Sato.run_generation` with mode `Type_checking | Test_generation`.

Each mode uses one first-class module of `Generator.Generator` as `Sato.run_generation`'s first argument (in `sato.ml`)

- `(module Generator.Make(Generator_answer.Natodefa_type_errors): Generator.Generator)`
- `(module Generator.Make(Generator_answer.Input_sequence): Generator.Generator)`

`Natodefa_type_errors` and `Input_sequence` are of module type `Generator_answer.Answer`. Themselves are less interesting, 
just converting the result to get the prompting answer to users (`answer_from_result`)