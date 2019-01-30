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