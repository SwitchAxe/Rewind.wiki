# WARNING, PLEASE NOTE:
## As of 31th May 2023 Rewind is going through a MAJOR rewrital process that includes (and focalizes on) its SYNTAX
## THAT MEANS you are under NO circumstance guaranteed that this document reflects the current Rewind syntax, until this warning goes away.
## PLEASE contact me if you're in doubt, or read the source code in the meantime.


# Rewind jump start!
Rewind is a powerful shell/programming language mix. With Rewind you have the full power of a shell _and_ a LISP!  
The next sections document some basic features of the language which have more or less consolidated, so you can count on them not changing much, if at all.

# First steps into the language
Rewind is essentially a LISP with less parens and a little more syntax eyecandy.
Your first steps in learning a new language will probably be printing, but in Rewind that's not very interesting, it's just a `print` function
call after all. Instead, I want to show you how to do more rather basic stuff, but that will get you really started on the language's idioms.  
First off, every line that starts with a `#` is a comment. It will not be executed by the interpreter, You can not escape a comment without
possibly running into a lexer error.

```
# all three statements print 3 on screen
+ 1 2
+ 1 1 1
* 3 1
```

```
# also prints 3
+ 1 2 (- 3 (/ 6 2))
```
Compare the above statement with the second mathematical solution to the expression, for clarity:  
$1 + 2 + (3 - (6 / 2)) = 1 + 2 + (3 - 3) = 1 + 2 + 0 = 1 + 2 = 3.$  

Rewind can also do comparisons:

```
# true
= 1 1
# false
= 1 2
# false
and (= 1 1) (= 1 2)
# true
or (= 1 1) (= 1 2)
```

There is also a `not` operator, a `!=` (not equal) operator, and many more (refer to procedures.hpp for the whole list of builtin Rewind
operators).

# Conditionals
Comparisons are effectively useless if one does not know at least *one* way to use them, so here's a few (more are planned and will be added in the future):

# Conditional lambdas
Generic lambda functions will be introduced later, but for now i'd like to focus on some other lambda-like language construct which is to be
preferred for a two-way (only two branches based on a single condition) conditional. The syntax is as follows:  
`(args...) cond(args...) ?=> if_true(args...), if_false(args...);`  
(note that the condition is to be put in round brackets for this to work, also the semicolon is part of the expression, as it terminates the lambda body.)
`args...` can be any number of formal parameters.  
`cond(args...)` can be any primitive or complex Rewind conditional expression, either as a function of `args...` or constant, or dependant on
some other variable outside of the lambda.  
`if_true(args...)` and `if_false(args...)` are both any valid Rewind expression, either as a function of `args...` or not (you are allowed to
reference variables outside of the lambda function, since it automatically captures its enclosing scope).

some examples of conditional lambdas include (assuming a function f has been defined, with arguments g and x, and it will just call g with x as an argument):  
```
# prints 7
f (x) (= x 0) ?=> + x 1, + x 2; 5
# also prints 7
f (x) (!= x 0) ?=> + x 2, + x 1; 5

# assuming that the variable a exists, this will print the result of 5 + (the value of a)
f (x) (!= x 0) ?=> + x $a; 5

# conditional lambdas with multiple arguments are supported, but 
# since our function only takes an argument, this will throw an error about the expected arity of f.
f (x y) (!= x y) ?=> + x y, - x y; 5 6
```
## The 'cond' special form
Conditional lambdas are truly elegant, but quite limited. Only one condition can be present, with a single instruction per-branch, and only a single `else` branch. The 'cond' statement solves all those issues. A 'cond' statement is composed of a series of list-like structures (in fact, these really are just lists in the codebase) of which the very first element is a condition or anything that can be converted to a boolean (however, if you put statements there, you're a horrible person and you should seek help), and the rest are statements (or anything really) that are evaluated in the order they are given. The rules for the conditions are as follows: any bareword gets converted to `true`; any string literal gets converted to `true` if it's non-empty, and `false` otherwise; any number gets converted to `true` if it's non-zero, and `false` otherwise; any non-empty list converts to `true`, and false otherwise. A `cond` has the following structure visually:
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
### Attention!
the 'else' keyword described in the example above is _not_ special syntax; it's just a bareword, so it automatically gets converted to `true`.

## The 'match' special form
There is yet another method to perform conditionals in a more concise way, in Rewind. This is the so-called
pattern matching. Suppose you want to branch on a single value, say an integer, that you get from a function call. You could  

```
(let v (foo))
(cond [(< v 5) (+ 1 2)]
      [(= v 10) (+ 1 2 3)]
      [else (+ 1 2 3 4)])
```
This adds a significant amount of boilerplate code just for these simple comparisons! While 'cond' is alright for more diverse branching, 
Rewind supports a simpler one, based on a subset of the language, which is more intuitive and easier to write too:  
```
(let v (foo))
(match v
       [(< 5) (+ 1 2)]
       [(= 10) (+ 1 2 3)]
       [_ (+ 1 2 3 4)]
```
or, more concisely:  
```
(match (foo)
       [(< x 5) (+ 1 2 x)]
       [(= y 10) (+ 1 2 3 y)]
       [_ (+ 1 2 3 4)])
```
The example above will match the `(foo)` function call, and for each branch, it will try and bind the result of `(foo)` to a variable
(the same variable name is allowed in different branches, i just wanted to show you that it is possible to use different ones!) and try to
verify the condition. If the condition holds, then the function call (or any expression really!) gets its local scope as if it were just
any other variable, and it gets resolved first if any other symbols had the same identifier. Then you can freely use that symbol in the
corresponding branch. This saves you one `let` statement, and thus there's a global variable less to consider in the grand scheme of things.
In Rewind, you should avoid all the useless global variables where a more elegant and composable solution is available.

Match does not only accept integers, but also any other datatype, with sensible restrictions. For instance, you would not want to compare two  
strings to see which one is "less" than the other without some ambiguity on your criterion, so using the `<` operator in 'match' for lists is  
forbidden, but you can compare them for equality just fine. Below is an example that shows off all the `match` operators for single values:  
```
(match "hello!"
       [(= s "good afternoon.")
        (print "Unexecuted")]
       [(= "good evening.")
        (print "nope")]
       [(in s ["good morning." "salutations."])
        (print "not right")]
       [(in ["Greetings."])
        (print "seriously?")]
       [_ (print "yes!! " _)])
```  
As you can see, the catch-all `_` block also binds the string to a variable (`_`) to be used in its block for referencing to the
string. In this case, `"yes!! hello!"` will be printed on screen.  
With this block, you can operate on lists too. Adding to the examples that have already been described (they all work on lists too as 
you would expect), you can also _destructure_ lists:

```
(match [1 2 [3 4]]
       [(a b (c d)) (print a b c d "\n"])
```  
What I've done here is take a list, and _bind_ every element of the list to an appropriate pattern, so that the single elements of the list
could be accessed individually by referring to the variables, instead of the literals. This is useful if the list you're matching is *not*
a literal, but rather some result from a function call, of which you don't know the values within. This is way more simple, elegant, and
readable than a `cond` monster with boolean operators all over the place, `and`s, `or`s and so on, for such a simple task. It also savs you
from having to rely on list extraction functions, which are unnecessary overhead in this case.

# Communicating with the outside world
Clearly, no shell is useful if it can't first execute stuff, fetch stuff, and make stuff communicate. We'll take a look at each of these things in this order.

## Executing external commands
Suppose you have the problem to list all the files in a directory. Yes, you _could_ (presumably?) write it all in Rewind and call your shiny new recursive function, **or** you can just...  
`(ls)`  
It's **this** easy.  
In general, you can call outside programs in much the same way you would call builtins, with little lexical differences. Clearly, you can also supply arguments to programs:  
`(ls -al)`  
You can also _assign_ the result of a program call to a variable, or otherwise put it anywhere a variable could go, such in fucntion calls or builtin operators and so on. The expressions  
`(let x (ls -al))`  
`(= (echo "ciao") "ciao")`  
are all valid, and the second yields `true`.  
But what if the program needs some special environment variables? You can use a special syntax for that:  
`((VAR1 VAL1) (VAR2 VAL2) ... (VARN VALN) cmd args...)`
## Fetching and setting environment variables
`(get VAR)` is the Rewind equivalent of the bash `$` operator **for environment variables only!**  
`(set VAR)` sets the corresponding environment variable. Please note, Rewind **does** have a `$` operator, but it's used in a related, albeit different, circumstance.
## Pipes
Executing one program is nice enough but what about two? Hell, what about **three**?  
In fact, Rewind supports arbitrary pipes with how many programs you wish for, all with an elegant syntax:  
`(-> (ls -al) (grep src))` Will execute `grep src` on the output of `ls -al`.  
You can obviously pass environment variables to the single commands in the pipes, like so:  
`(-> ((A "B") ls -al) ((C "D") grep src))`  
And you may as well use pipes to assign their final output to variables, pass them as arguments to functions, etc.
### A side note: redirection
Rewind has support for append-mode redirection to files with the `>` operator for external commands:
`(> (ls -al) file.txt)`
`(> (-> (ls -al)) file.txt`
The above statements are perfectly equivalent. Yes, you can technically make pipes of a single command, why do you ask?  
The `++>` operator is an alias for `>` except it also accepts string literals/barewords/other "unevaluated" values, and the `+>` operator is an *overwrite-mode* alternative, with the exact same considerations on values.

# Naming stuff: variables
Rewind supports naming special values to give them meaning and thus referring to them later with their name instead of a "magic number" you have to guess the significance of. These are called variables (because they can change!).  
We saw an example earlier, so let me refresh your memory. This is a variable declaration:  
`(let x (ls -al))`  
The keyword to use is `let` and it's followed by your chosen name and the value you want to refer to when using the name. When using `x`, now, you will always refer to the output of 'that one `ls -al` you gave earlier'. You can assign any language object to variables, such as strings, barewords, numbers, booleans, and other variables.  
When using a variable in a normal circumstance, **no extra care is usually necessary**. That is, you can just use the name and you're done.  
There are however exceptions. In fact, there's just one. Consider pipes again...
`(-> (ls -al) (grep src))`
What if you have (for... any reason) a variable named `src`. What on earth should the interpreter do? grep the literal `src` or the content of the `src` variable? It's ambiguous!  
In fact, the interpreter *does* make a choice, and it's to grep for the `src` bareword, but that's not what you might be thinking when you write a code snippet! So let's clarify here, with yet another operator:  
`($ var)` yields the contents of `var`, or the empty string if `var` is not defined:  
`(ls ($ dir))` (`dir` has been previously defined)  
`(-> (ls -al) (grep ($ entry)))` (`entry` has also been previously defined).

# Naming stuff: functions
Suppose you got a statement or block of statements you do often. Yes, you _could_ keep copypasting it around, but that's a hassle if you need to change it (if, for instance, you find an error or inaccuracy in the code) everywhere. Also, the code quickly becomes unnecessarily long and less composable, reusable, and generally bad.  
**Functions** solve this problem by grouping together related statements that do a certain task. Functions in rewind are still defined with the `let` keyword, like so:  
`(let id (args...) statements...)`  
`args...` is any number of _positional arguments_ to your functions. A function may require 0 arguments; it is permitted, but discouraged. Each argument is like a variable, and the interpreter will solve conflicts between arguments and actual variables by first trying to evaluated the name as a function argument, and if nothing is found, then as a variable. An example of a function definition is as follows:  
`(let sqr (x) (* x x))`  
This nice function performs the simple act of squaring a number, so `(sqr 5)` yields 25, `(sqr 6)` gives us back 36, and so on...  
Functions are composable, meaning that the code  
```
(let sqr (x) (* x x))
(let +1 (x) (+ x 1))
(+1 (sqr 5))
```  
is interpreted correctly, and its result is 26. If you have a hard time understanding why, try to resolve the function calls from the most inner one, and assign a unique variable to each step. For instance, with the example above, you could do:  
$f(x) = x + 1$  
$g(x) = x^2$  
$f(g(5)) = ?$  
Then...  
$y = g(5)$  
$f(y) = f(25) = 25+1 = 26$  
And done! wasn't hard, right? You can do this with any level of nesting, and with multiple function calls per level. With some practice, you'll get to do this naturally, without even the need to think about it.  
## Recursion or: how i learned to stop worrying and love the procedure
In other languages, iteration is often achieved by means of loops.  
In Rewind, you can instead use _recursion_ for that.  
Recursion is, broadly speaking, when a function is defined in terms of itself. Pick the factorial as an example:  
$0! = 1$  
$n! = n \cdot (n - 1)!$  
So that $5! = 5 * 4 * 3 * 2 * 1 * 1$ (can you see why? Hint: keep function composition in mind!)  
Rewind supports this form of iteration, which is not, at first sight, equal to looping, since you don't traverse a sequence of elements (in reality, you do, but that's another story...). This is called recursion, and it's much more powerful, albeit inefficient, than simple for-loops or while-loops:  
```
(let ! (n)
    (if n
        (* n (! (- n 1)))
        1))
```  
`(! 5)` computes `120`, which is the result of $1 \cdot 2 \cdot 3 \cdot 4 \cdot 5$, as we expected.
### A side note: Higher Order Functions (HOFs)
There's a somewhat 'weird' (at least at first thought, then it becomes intuitive, i promise) concept in computer science or mathematics, or even programming, called higher order functions. What they are, is essentially a function being able to be passed as an argument... to another function? And then you can... return a function? What on earth?  
It all becomes way more understandable when you think of generalizing your code. Suppose you want to create some buttons in an interface. Instead of creating 10 different types of buttons for each possible action, you can create just **one** and require the function signature (name of the function + its arguments + (not in Rewind) its return type) to have an additional argument, called the _callback_, which is a function that gets executed each time the button is activated. An hypothetical button could be implemented in Rewind like this:  
```
(let button (color size callback)
   ...
   (callback)
   ...)
```  
You can then call the function with a previously defined callback. This doesn't really solve the problem, since now you have 10 different functions to define...  
This problem is definitely solved with lambda functions, also called anonymous functions, which are functions with no name that you often can define anywhere, even as arguments to other functions. Rewind supports lambda functions with the following Syntax:  
`(let (args...) statements...)`  
You can use them like this:  
`(button red huge (let (color) (do_fancy_stuff color)))`  
i.e. you can use them to assign parameters (color, size, callback...) to a function you can call (in this case, callback is a function that just calls `(do_fancy_stuff color)`). Lambda functions are useful in several other ways. Imagine you wanted to map a sequence of numbers to their squares. Yes, you _could_ define a function just for this very niche (and utterly pointless, but educative enough) purpose, or you can do this (much nicer and cleaner):
```
(let rest (l) (tl (length l) (tl (- (length l) 1) l)))
(let map (f l)
    (if (= l [])
        []
        (++ (f (first l)) (map f (rest l)))))
(map (let (x) (* x x)) [1 2 3 4 5])
```  
Which gives you the expected result of `[1 4 9 16 25]`. Without lambdas, you would have had the need to define an auxillary function just for **this** call to `map`! How ugly!  
The above snippet is fully complete, and is interpreted just fine by Rewind. Lots of functions are introduced there, as it's your very first "somewhat complete" Rewind program. They will be introduced, together with lists, in the next section.

# Lists
Rewind's data structure of choice is a list. They are different from traditional LISP lists, in which lists in Rewind don't represent anything
special like binary trees and so on. In fact, you can't really treat them as binary trees with just the Rewind language.  
Lists in Rewind are more like mathematical tuples, if you think about it: collections of elements, possibly with repetitions, and where
the order of the elements matters. That's it.  
The `map` function above returns a list, for example. But also `(++ [1 2] [3 4])` returns a list: `[1 2 3 4]`, so it's permitted to create
lists from other lists. You can also create lists without other lists, with recursion. For example:

```
(let range (inf sup)
    (cond [(= inf sup) []]
          [else (++ inf (range (+ 1 inf) sup))]))
(range 0 5)
```
This will print `[0 1 2 3 4]` on screen. You only need an empty list as the final (sometimes called _base_) case of the recursion, but you 
can also put `sup` where `[]` is if you need `range` to return an inclusive range between `inf` and `sup`.

the `++` operator is very flexible: it can add together lists with lists, and lists with non-lists. How convenient!  
There are also `delete`, `insert`, `first` procedures, among many more, that specifically operate on lists. From the `map` example in the
previous section, some more operators have been introduced:  
```
# returns the last n elements of l, in reverse order.
(tl n l)
# returns the first element of l, or [] if l is empty.
(first l)
# returns the length (number of elements) of l.
(length l)
```
There is also a `hd` function, analogous to `tl`, to take the first `n` elements of `l` in the order they appear in `l`:
`(hd 2 [1 2 3 4 5])` will return `[1 2]`.