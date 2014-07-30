## The jq interpreter stack

The jq [[interpreter]]'s stack is about what one would expect: a stack.
It contains three kinds of things:

 - jv values (the C API's representation of values with JSON
   representations)
 - jq function call activation frames (frames)
 - "fork points"

jv values are fixed-sized.

Frames are fixed-sized for any given function.  The size of a frame can
always be determined from context.  Local variables in frames store jv
values.

Fork points are fixed-sized.

Fork points mark places where the stack was "forked", as if a new stack
had been allocated, as if forks were co-routines.  Resuming a stack
from a later fork does require unwinding all the forks between the
current stack location and the call frame at the top of the fork to be
resumed.

The jq interpreter state structure records the current frame and fork
point "addresses" (i.e., stack indices, not absolute memory pointers).

Cleanup of the stack is simple (see `stack_restore()`): find the current
frame, free all jv values in the frame and past it, pop the frame,
repeat until we reach a fork point.  Complete cleanup consists of
repeatedly applying stack_restore() until there remain no fork points or
anything else on the stack.

Look ma', no leaks!

Fork points are used in the [[backtracking]] machinery: on backtrack we
stack_restore() to the nearest fork point and resume the interpreter
there (with a flag set to indicate that we've backtracked; some opcodes
act differently on backtrack).
