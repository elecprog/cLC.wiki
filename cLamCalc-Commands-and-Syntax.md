The cLC supports a set of commands and has a syntax for lambda expressions, we will discuss both on this page.

## Commands
* \<lambda expression>  
  -> Full expansion is tried for the expression, if there's a result it will be shown.

* `let` \<new global> `=` \<lambda expression>  
  -> If the expansion can be fully reduced sets the global equal to that reduced form.

* `fold` \<lambda expression> `into` \<global1> \<global2> <...>  
  -> Tries to fully expand the expression and then shows the first listed global which
     is equivalent to that reduction.

* `weak` \<lambda expression>  
  -> Tries to expand the expression to a weak head normal form then shows the result,
     useful for expressions which wouldn't terminate reducing otherwise.

* `wlet` \<new global> `=` \<lambda expression>  
  -> Equivalent to `let` only reduces the expression to a weak head normal form.

* \<LamCalc command> `--` \<comment>  
  -> Everything after `--` is ignored.

* `clear`  
  -> Clears the terminal.

* `info`  
  -> Shows information about the cLC.

* `exit`  
  -> Closes the cLC.

## Syntax
> **Note:**  
> In the cLC one can use `\` as `λ`, both characters are threaten the same.

### Variables
In the cLC there are two types of variables, those that are bound by a lambda abstraction and those that were defined earlier (we'll refer to these as 'globals'). Free variables are *not* allowed inside of the cLC (do note that the underlying library - LamCalc - *does* support these) as disallowing these gives us guarantees about the expressions given.

Variables in the cLC can be of arbitrary length and are separated by spaces. However they can't start with a `λ` or `\` nor contain spaces.
### WIP