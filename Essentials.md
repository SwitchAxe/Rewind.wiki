# Rewind jump start!
Rewind is a powerful shell/programming language mix. With Rewind you have the full power of a shell _and_ a LISP!  
The next sections document some basic features of the language which have more or less consolidated, so you can count on them not changing much, if at all.

# Arithmetic operators  
  
| Operator name | Syntax                           | Description |
|---------------|----------------------------------|-------------|
| +             | `(+ ...)`                        | Performs addition of the supplied integers |
| -             | `(- ...)`                        | Performs subtraction of the supplied integers |
| *             | `(* ...)`                        | Performs multiplication of the supplied integers |
| /             | `(/ ...)`                        | Performs a division between the supplied integers such that `(/ a b ...)` = ${a \over b} \over ...$

# Comparison operators
| Operator name | Syntax    | Description |
|---------------|------------|-------------|
| =             | `(= ...)`  | Returns true if the supplied _values_ (not necessarily integers) are all equal |
| !=            | `(!= ...)` | Returns true if not all the values are equal (there's at least one value different from the others) |
| <             | `(< ...)`  | Returns true if every _integer_ supplied is strictly greater than the previous one |

# Conditionals
Comparisons are effectively useless if one does not know at least *one* way to use them, so here's a few (more are planned and will be added in the future):
## The 'if' special form
The 'if' special form is one of the few special expressions in Rewind. Those are called special forms because their execution is not dictated by the normal rules of the language, and instead their arguments are only evaluated when the special form is. In this case, 'if' first evaluates the condition, and then branches on to one of its other two (and only two!) arguments for branching. You are *not* expected to supply more than 3 arguments to an 'if' statement; only one action can be performed per-branch and there's no plan to add a `(begin ...)` block to hack around this. If you really need such a thing, the `cond` block will be introduced later. An if has this structure:  
`(if <condition> <if-true> <if-false>)`.  
For instance, the following snippet:
`(if (= 1 2) (+ 1 2 3) (* 3 5))`  
Will execute the multiplication of 3 and 5, resulting in 6, since `(= 1 2)` yields `false`.
## The 'cond' special form
As we introduced earlier, an 'if' is quite limited in its capabilities. Only one condition can be present, with a single instruction per-branch, and only a single `else` branch. The 'cond' statement solves all those issues. A 'cond' statement is composed of a series of list-like structures (in fact, these really are just lists in the codebase) of which the very first element is a condition or anything that can be converted to a boolean (however, if you put statements there, you're a horrible person and you should seek help), and the rest are statements (or anything really) that are evaluated in the order they are given. The rules for the conditions are as follows: any bareword gets converted to `true`; any string literal gets converted to `true` if it's non-empty, and `false` otherwise; any number gets converted to `true` if it's non-zero, and `false` otherwise; any non-empty list converts to `true`, and false otherwise. A `cond` has the following structure visually:
```
(cond [<condition> <if-true>...]
      [<condition> <if-true>...]
      ...
      [<condition> <if-true>...])
```
As an example, this is an overly useless `cond` block to show off its imperative nature:
```
(cond [(= 1 2) (+ 1 2) (+ 1 2 3)]
      [(< 2 1) (- 1 2) (- 1 2 3)]
      [else (* 3 5)])
```
### Note!
the 'else' keyword described in the example above is _not_ special syntax; it's just a bareword, so it automatically gets converted to `true`.

# Communicating with the outside world
Clearly, no shell is useful if it can't first execute stuff, fetch stuff, and make stuff communicate. We'll take a look at each of these things in this order.

## Executing external commands
Suppose you have the problem to list all the files in a directory. Yes, you _could_ (presumably?) write it all in Rewind and call your shiny new recursive function, **or** you can just...  
`(ls)`  
It's **this** easy.  
In general, you can call outside programs in much the same way you would call builtins, with little lexical differences. Clearly, you can also supply arguments to programs:  
`(ls -al)`  
But what if the program needs some special environment variables? You can use a special syntax for that:  
`((VAR1 VAL1) (VAR2 VAL2) ... (VARN VALN) cmd args...)`