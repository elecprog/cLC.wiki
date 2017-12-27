This page gives an overview of the library.

## Data types
LamCalc contains three datatypes and one interface to represent lambda terms:

- `LamTerm` (interface) is implemented by all three data types.
- `LamExpr` (`[]LamTerm`) represents a lambda expression.
- `LamAbtr` (`[]LamTerm`) represents a lambda abstraction.
- `LamVar` (`uint`) is the De Bruijn index of a (free) variable minus one.

Thus as an example, the lambda term (λ*x*.(λ*y*.*y* *x*) *x*) *v* *w* becomes:

```
LamExpr{
    LamAbst{
        LamVar(0),
        LamAbst{
            LamVar(0), LamVar(1),
        },
        LamVar(0),
    },
    LamVar(0), LamVar(1),
}
```

As you can see this entire structure is a `LamTerm`.



## Functions defined on `LamTerm`s

- `Equivalent(LamTerm) bool`

Checks if self and the parameter are syntactically equal.


- `String() string`

Returns the object as a string.


- `Simplify() LamTerm`

Removes any unnecessary brackets from the object.


- `Reduce() (LamTerm, error)`

Reduces the object using the fastest method available (currently `NorReduce()`).


- `NorReduce() (LamTerm, error)`

Reduces the object using normal order reduction.


- `WHNF() LamAbst`

Transforms the object to a weak head normal form (usually by applying the inverse of η-reduction).



## Variables

- `var MaxReductions = 10000`

Defines the maximum amount of reductions that are tried by the library before returning an error (useful when, for example, you try to expand the Y combinator).

If set to a negative value it will keep on expanding indefinitely.