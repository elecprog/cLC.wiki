The cLC supports a set of commands and has a syntax for lambda expressions, we will discuss both on this page.

## Syntax of lambda expressions
> **Note:**  
> In the cLC one can use `\` as `λ`, both characters are threaten the same.

### Variables
In the cLC there are two types of variables, those that are bound by a lambda abstraction and those that were defined earlier (we'll refer to these as 'globals'). Free variables are *not* allowed inside of the cLC (do note that the underlying library - `lamcalc` - *does* support these) as disallowing these gives us guarantees about the expressions given.

Variables in the cLC can be of arbitrary length and are separated by spaces. However they can't start with a `λ` or `\` nor contain spaces.

### Lambda abstractions
> **For people familiar with lambda calculus:**  
> The syntax may seem similar to traditional lambda calculus notation, however the 'syntactic sugar'
> where λ*x*.λ*y*.*y x* becomes λ*x y*.*y x* is *not* supported!
>
> Everything else is as usual: application is left associative, abstraction is right associative, *etc*.

A lambda abstraction is defined by writing a `λ` (or `\`) followed by a valid variable, which will be bound
by the abstraction, a full stop `.` and then the abstraction's body, consisting of global or bound variables
and/or lambda abstractions eg. `λx.λy.x y`.

Unlike abstraction application, which is left associative, the lambda abstraction itself is right
associative, thus the example above is interpreted as `λx.(λy.x y)`.

## Commands
* \<lambda expression>  
→ Normal order expansion is tried for the expression, if there's a result it will be shown.

* `let` \<new global> `=` \<lambda expression>  
→ If the expansion can be fully reduced sets the global equal to that reduced form.

* `apor` \<lambda expression>  
→ Applicative order expansion is tried for the expression, if there's a result it will be shown.

* `alet` \<new global> `=` \<lambda expression>  
→ Equivalent to let but uses applicative order.

* `fold` \<lambda expression> `into` \<global1> \<global2> \<...>  
→ Tries to fully expand the expression and then shows the first listed global which is equivalent to that reduction.

* `weak` \<lambda expression>  
→ Transforms the expression to a weak head normal form, then shows the result. Useful for expressions which wouldn't terminate reducing otherwise.

* `wlet` \<new global> `=` \<lambda expression>  
→ Equivalent to `let` but only transforms the expression to a weak head normal form.

* \<command> `--` \<comment>
→ Everything after `--` is ignored.

* `help`
→ Shows help for the cLC.

* `clear`
→ Clears the terminal.

* `info`
→ Shows information about the cLC.

* `exit`
→ Closes the cLC.