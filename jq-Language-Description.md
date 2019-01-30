# WARNING: THIS IS A DRAFT

## Purpose of this Page

The jq documentation is written in a style that hides a lot of important detail because the hope is that the language feels intuitive.  Some users need documentation that includes that detail.

## The jq Language

jq is a functional programming language with second-class higher-order functions.

Every expression is a closure, or "thunk", if you wish, that gets applied to a singular input value.

Functions can be defined, and they too also get applied to a singular input value, but they may also get additional argument expressions (closures, thunks).

The output(s) of an expression can be passed to another using the `|` operator.  `expressionA | expressionB` applies `expressionA` to some input, then `expressionB` to all the outputs of `expressionA`.

As far as the jq language is concerned, a complete jq program is applied only to one singular input value, but the jq command-line processor generally evaluates the jq program on all the inputs to the command-line processor by restarting the jq program after each input.

The input to an expression can be referred to explicitly as `.`.  This is useful because jq lacks automatic currying, thus an expression that adds `1` to its input reads like so: `. + 1` (or `1 + .`).  The `+` operator is syntactic sugar, and `. + 1` desugars to `_plus(.; 1)`; similarly for other infix operators and the prefix unary operator `-`.

The only types available to jq programs are JSON types: scalars (`null`, boolean `true` and `false`, numbers, and strings) and non-scalars (objects and arrays).

Expressions are _not_ a value type, even though expressions can be passed to functions -- a functions expression arguments are thunks which can only be applied by referring to their lexical names, but these can never be saved as values in arrays, or objects, or as scalars, and thus they cannot be output.  Thus in `def muladd(m; a): (. * m) + a;` the `m` and `a` symbols are as-if functions that are applied, so `muladd(5; 1)` does the obvious thing, but `muladd(.+1; ./2)` might be less obvious: it is akin to writing `(. * (. + 1)) + (./2)`.  This, plus jq's generator/backtracking semantics, and recursion jq's tail-call optimization, allows jq functions to implement powerful abstraction.

## Lexical Symbol Bindings

In jq there are two types of symbols: function symbols, and value symbols.

Function symbols are any ident-like symbols, while value symbols are any ident-like symbols prefixed with a `$`.

Thus `$foo` is a symbol that evaluates to a value, while `foo` is a symbol that evaluates to a function (or closure/thunk).  Though even a data symbol is an expression, and thus a function, one that ignores its input and always outputs the value bound to that data symbol.

A symbol (in any context other than where it gets defined) always effectively applies the function named.  `$foo` is a function that ignores its input and produces the value that `$foo` is bound to.  `foo` is some function that gets applied to its input.  `foo(expr)` is a function that gets applied to its input -- what it does with `expr` is up to it.

Functions are defined with `def IDENT: BODY;` or `def IDENT(arg0; arg1; ..; argN): BODY;`.  Any reference to the function's name in the body is bound to the same, which then allows recursion.

Note that `foo`, `foo(expr)`, `foo(expr0; expr1)`, and so on, are all different functions.  The number of arguments passed determines which `foo` is applied.

Data symbol bindings are introduced with `expr as $NAME | ...`.  The `|` is required.  The binding is visible to all expressions to the right of the `|`.

Lexical bindings shadow earlier bindings of the same names.  For example:

```
def foo:
  def foo:
    def foo: .+1;
    foo*3; # (.+1)*3
  foo+5;   # ((.+1)*3)+5)
```

Function symbol bindings are introduced only by `def`s.  The names of the argument thunks are lexical bindings available to the body of the function -- and to the functions defined inside that function.

## Data Flow

Recall that every expression gets a singular input value, and that expressions can be chained with `|`.

This means that values flow from left to right.  Each expression can transform/replace a value, or backtrack, and so on.

## Generators and Backtracking

...

## Examples

...

## Reductions

...