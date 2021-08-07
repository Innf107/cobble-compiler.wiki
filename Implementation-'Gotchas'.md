This page keeps track of common 'Gotchas' in the implementation of the compiler to (hopefully) aid in debugging confusing bugs and sanity checking implementations.

- 0 is an *invalid* function pointer
- In all CPS passes, Continuations are always passed as the *first* argument
- Regular registers are prefixed $, special registers are prefixed %