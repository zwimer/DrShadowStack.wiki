# General Shadow Stack

A shadow stack is simply a stack of addresses that future `ret` instructions must call. Whenever a `call` instruction is used, the address the function called should return to is pushed onto the stack. Whenever a `ret` instruction is called, the return address is checked against the top of the shadow stack, then the stack is popped.

# Mode specific

## Internal Shadow Stack

The internal shadow stack mode utilizes DynamoRIO to store the shadow stack within a the program itself, unprotected by `mprotect`. By doing this, on a `call` or `ret` instruction, no syscalls must be made. Note that syscalls are more than an order of magnitude slower than a single instruction.

Because the internal shadow stack makes DynamoRIO responsible for killing the process on a shadow stack mismatch, if a mismatch occurs the function symbols that caused the mistmatch will be printed out, if available.

## External Shadow Stack

The external shadow stack mode utilizes DynamoRIO to send the addresses to an external shadow stack. This requires a `write` syscall on each `call` instruction. On each `ret` instruction, a `write` must be called then the program will halt via a `read` syscall for a continue message. The sever will have one `read` / `write` syscall to match each by DynamoRIO.