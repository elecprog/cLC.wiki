The following tries to be a short introduction on lambda calculus, however the focus is mostly on the details which were important to its implementation in LamCalc, there is probably better literature available about this topic.

This page is however *not* meant as a guide on how to use LamCalc, for that see [[the LamCalc interface|Using LamCalc in your own projects]].

## Basic operations of the lambda calculus
We do not provide the entire formal definition of the axioms nor the lambda calculus itself, however the text here should be able to give you a grasp for what is happening in the background of LamCalc.

### α-conversion
Informally this come down to: the naming doesn't matter.

Formally one writes: (λ*x*.*M*[*x*]) = (λ*y*.*M*[*y*]) for any variable *y* which is not bound in *M*.

For example λ*x*.*x* is α-equivalent to λ*y*.*y*.

Inside of LamCalc α-conversion is never needed as we use (slightly modified) De Bruijn indexes, which means that a variable is represented as a number, this number is equal to the amount of abstractions between the variable and its binding abstraction. Traditionally De Bruijn indexes start counting at 1 (thus 1 means that the variable is bound by the current abstraction) however inside of LamCalc we start counting at 0 to use the full range of unsigned integers.

De Bruijn indexes make α-conversion unnecessary as α-equivalence comes down to syntactic equivalence.

### β-reduction
Also known as abstraction application. We substitute the bound variable by the term right after the lambda abstraction (application is left associative).

Formally: ((λ*x*.*M*) *E*) -> (*M*[*x* := *E*])

Internally in LamCalc application means exactly the same, however we do have to heighten and lower the De Bruijn indexes where needed and keep track of which index has to be replaced (eg. when replacing inside of a contained abstraction we have to replace the index one higher).

### η-conversion
This is one extra reduction rule which isn't included inside of β-reduction. When we have an abstraction of the form: λ*x*.*M x*, where *x* does not appear as a free variable inside of *M*, the abstraction is equivalent to *M*.

This rule is also implemented inside of LamCalc

## Normal forms and reduction order
### WIP