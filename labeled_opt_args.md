# Labeled and Optional Arguments.

## Labeled arguments.

### Labeled arguments in function definitions.

Consider the following declaration:

```ocaml
 let id ~name:arg = arg
```

in which:
- *name* is the argument's **label**
- *arg* is the **actual variable** corresponding to the argument that has to be used in implementation.

In pseudo-BNF notation it gives:

 labeled_arg := **~** \<label\> **:** [ ( ] \<arg_def\> [ ) ]


Labels follow the same syntactic rules than identifiers.

#### Syntactic Sugar.

```ocaml
 let id ~name = name
```

is a syntactic sugar for

```ocaml
 let id ~name:name = name
```

### Labeled arguments in function definitions with explicit typing.

To add explicit typing to function definitions, the previous syntactic sugar cannot be used.
Explicit typing can only be added to variables.

```ocaml
 let id ~name:(name:string) = name
```

### Labeled arguments in function signatures.

```ocaml
 val id: name:`a -> `a
```

Note that there is no **~** in signature.

## Optional arguments.

### Optional arguments in function definitions.

Consider the following declaration:

```ocaml
let greet ?(language="fr") who = match language with
| "en" -> "hello " ^ who
| "fr" -> "bonjour " ^ who
| _    ->  who
```
It declares a function with an optional argument (language) with default value "fr".

A label can also be used:

```ocaml
let greet ?lg:(language="fr") msg = match language with
| "en" -> "hello" ^ msg
| "fr" -> "bonjour" ^ msg
| _    ->  msg
```

In pseudo-BNF notation it gives:

optional_arg := **?** [ \<label\>  **:** ] **(** \<arg_def\> **)**

It looks like labeled argument except **~** is replaced by **?** and parenthesis are not optional but label is.

### Optional arguments in function definitions with explicit typing.

The previous definition with explicit typing for the optional argument can be written:

```ocaml
let greet ?lg:(language:string="fr") who = match language with
| "en" -> "hello " ^ who
| "fr" -> "bonjour " ^ who
| _    ->  who
```

### Optional arguments in function signatures.

The signature of the previous greet function is:

```ocaml
val greet: ?language:string -> string -> string
```

# Using labeled and optional arguments.

### Calling functions.

#### Using labeled arguments.

Labeled arguments can be used at any position using the following syntax:
**~** <label> **:** <value>

```ocaml
 let id ~name:(name:string) = name

 let me = id ~name:"myself"
```

#### Using optional arguments.

##### Optional arguments with ~ syntax.

The same syntax than the one for labeled arguments can be used with optional arguments:

```ocaml
let m = greet "foo" ~lg:"en"
```

##### Optional arguments as Option.
* Optional arguments can also be passed as Option using the  **?** syntax:

```ocaml
let m = greet ?lg:(Some "en") "foo"
```

* Passing None is then equivalent to use the default value (if defined):

```ocaml
let m = greet ?lg:None "toto"
```

When defining a function with optional arguments if no default value is given, None is used as default value ("None as the default value by default")

* Both notations can be used whether or not a default value was definied.

```ocaml
(* val f1 : ?a:int -> int -> int = <fun> *)
let f1 ?a b = match a with | None -> b + 1 | Some x-> b + x

(* val f2 : ?a:int -> int -> int = <fun> *)
let f2 ?(a=1) b = a + b
```
Note that signatures are the same.

Previous definitions are equivalent and both notations can be used to pass in optional arguments.

```ocaml
let x = f1 ~a:3 2
let y = f1 ?a:Some 3 2

let z = f2 ~a:3 2
let t = f2 ?a:Some 3 2
```

#### Variables punning.

* Passing in variables in function calls can be omitted if variable names are the same than labels.

```ocaml
let name = "myself" in id ~name
```

is equivalent to:

```ocaml
let name = "myself" in id ~name:name
```
This works also for optional arguments:

```ocaml
let lg = "en" in greet ~lg "foo"
```

* Variable puning also works with the **?** syntax (for optional arguments):

```ocaml
let lg = None in greet ?lg "toto"
```

### Use cases and pitfalls.

#### Using already defined default value.

Variable punning and None as default value by default can be used to enable one not to force default value when using a function that has an optional argument with default value while making it still possible to change this default value.

For instance in the following example, **concat** has a default value but no choice is made when defining **upper_concat**. Instead, the default value is defined by **concat** implementation.
But the default value can still be overloaded.

```ocaml
let upper_concat ?sep x y = concat ?sep (uppercase x) y
```

#### Inference of labeled and optional arguments

As labeled and optional arguments can be used at any position, there are several function signatures matching a given function call.

So when the compiler infers the signature of a function, it makes the following choice:
- it prefers labeled to optional arguments when the ~ syntax is used,
- the position that is retained is the one that is actually used.

#### Labeled arguments and high-order functions.

As labeled and optional arguments are part of function signatures, the order of arguments matters when functions are used in high-order ccontext (i.e as a value).

Consider the following declarations:

```ocaml
let g ~first ~second = first + second

let h ~second ~first = first + second

(* val apply_pair : 'a * 'b -> (first:'a -> second:'b -> 'c) -> 'c *)
let apply_pair (first,second) f = f ~first ~second

```

*apply_pair* can be used with *g* but not with *h* (because of the type infered for the function f).

One can force the type of the function by explicit typing:

```ocaml
(* val apply_pair : int * int -> (second:int -> first:int -> int) -> int *)
let apply_pair (first,second) (f:second:int->first:int->int) = f ~first ~second

```
With this definition *apply_pair* can be used with *h* (but not with g).

#### Optional arguments erasure.

The fact that optional arguments are replaced by a defaut value when they are not provided is called **erasure**.
Erasure occurs when the first positional argument (i.e not labeled nor optional) placed after the optional one is set.
As a consequence:
- an optional argument definied in last position cannot be erased,
- in functions for which there are only optional and labeled arguments, optionals arguements cannot be erased.

# References.
- [https://www.cs.cornell.edu/courses/cs3110/2019sp/textbook/basics/arguments.html](https://www.cs.cornell.edu/courses/cs3110/2019sp/textbook/basics/arguments.html)

- [Real World Ocaml (labeled arguments)](https://dev.realworldocaml.org/variables-and-functions.html#labeled-arguments)

- [Real World Ocaml (optional arguments)](https://dev.realworldocaml.org/variables-and-functions.html#optional-arguments)

- [Real World Ocaml (inference of labeled and optional arguments)](https://dev.realworldocaml.org/variables-and-functions.html#inference-of-labeled-and-optional-arguments)
