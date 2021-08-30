# Tail-recursive function
- A function is recursive if it contains a call to itself (within recursive expressions)
- A function is tail-recursive when recursive expressions are reduced to recursive calls.
- In functional languge, a standard trick to get tail-recursive functions is to use an extra parameter (often called accumulator - acc) to store intermediate results to avoid them to be stacked.


# Example with function map

## Non tail-recursive version of map
This is a **non tail-recursive** version of map:

```ocaml
let rec map l f = match l with
| [] -> []
| hd::tl -> (f hd) :: map tl f
```
Here the recursive expression: ***(f hd) :: map  tl f*** is not reduced to call to ***map***.

Note that the keyword **rec** shall be used.

## Tail-recursive version map

### 1st version
Here is a **tail-recursive** version of map:

```ocaml
let map l f =
  let rec map_rec acc l f = match l with
  | [] -> acc
  | hd::tl -> map_rec ((f hd)::acc) tl f
  in
  map_rec [] l f
```
### 2nd version
```ocaml
let rec map ?(acc=[]) l f = match l with
| [] -> []
| hd::tl -> map ?acc:((f hd) :: acc) tl f
```
