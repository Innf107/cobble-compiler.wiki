Inside the compiler and runtime there are a few special values and registers.
This page aims to keep track of them.

# 0
- 0 is the address of the *halt* CPS continuation. **Crucially, this means that valid ASM function pointers CANNOT be 0!**

