### Cartesian Products

Nobody expects cartesian products.  But that's exactly what jq is geared to produce at the slightest misstep.

### Generator Expressions in Assignment Right-Hand Sides

Generator expressions in assignment RHS expressions are likely to surprise users.  Compare `(.a,.b) = (1,2)` to `(.a,.b) |= (.+1,.*2)`.

### Backtracking (`empty`) in Assignment RHS Expressions and Reductions.

Ditto.  `.a=empty` and `.a|=empty` behave differently.  `1 | reduce 2 as $stuff (3; empty)` produces null, which might be surprising.  These behaviors are not well-defined and may change in a future release.

### Multi-arity Functions and Comma/Semi-colon Confusability

`foo(a,b)` is NOT the same as `foo(a;b)`.  If `foo/1` and `foo/2` are defined then you'll silently get the wrong behavior.  For example, `foo(1,2)` is a call to `foo/1` with a single argument consisting of the expression `1,2`, while `foo(1;2)` is a call to `foo/2` with two arguments: the expressions `1`, and `2`.