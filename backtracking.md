The jq language is a generator/backtracking-type functional language.
Expressions produce zero, one, or more results.  Producing zero results
is the same backtracking, and as a result the `empty` builtin triggers
backtracking.

When backtracking the VM unwinds the stack, freeing garbage as it goes,
until it finds an opcode that has on-backtrack semantics, restarting at
that point.  The resumed instruction can do a variety of things as a
result, such as: produce the next result in some low-level operation
(e.g., `INDEX`, for `.[]`).  Generators work by catching backtracking
and producing the next value until there are no more values to produce,
in which case they backtrack.

TODO: expand heavily on this subject.
