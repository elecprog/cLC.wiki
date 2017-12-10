Here we will list the most important commands for the cLC:

(for the more general syntax: visit [[this|LamCalc-syntax]] page)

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