Throughout the compiler and runtime there are a few special values and registers.
This page aims to keep track of them.

# Halt/0
- The *halt* CPS continuation is represented as an ASM function pointer with address 0. **Crucially, this means that valid ASM function pointers CANNOT be 0!**

# %return
- This register keeps the return address, which is the address that an ASM block jumps to after it's instructions have been run. (The actual instruction is really a call, but because it is always the last instruction in a Block, the call effectively behaves like a jump.)
