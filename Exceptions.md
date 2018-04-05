# Exceptions

A basic shadow stack can do a lot, however many programs will be killed by it, despite not being hacked. There are multiple reasons a shadow stack may be overly restrictive. This page lists a few of these exceptions, ways to deal with them, and whether or not DrShadowStack handles them.

---

# Table of Contents
1. [Supported](#supported)
	+ [Signal Handlers](#signal-handlers)
2. [Planned Support](#planned-support)
	+ [longjmp](#longjmp)
	+ [Retpoline](#retpoline)
3. [No Support Planned](#no-support-planned)
	+ [Self Modifying code](#self-modifying-code)
	+ [Misuse of vfork](#misuse-of-vfork)

---

# Supported

## Signal Handlers

DrShadowStack currently supports these.

Whenever the kernel sends a non-blocked and non-ignored signal to a process, the kernel changes the PC of said process to the start of the registered signal handler. Once that occurs, the program resumes from the start of the signal handler. Notice that here, the function is entered without a `call` instruction- but it still ends with a `ret` instruction.

Many things use signals internally, such as `wait()`, catching `SIGINT` when the user Control-C's. DrShadowStack will allow functions like this to proceed normally.

# Planned Support

## longjmp

DrShadowStack will support this in the future.

`setjmp` and `longjmp` are `C` functions that allow avoiding multiple `ret` instructions by simply jumping out multiple stack frames in lieu of calling ret multiple times. This is used primarily by older processes and often for performance. It is like a `goto` statement that is allowed to exit the current function.

## Retpoline

DrShadowStack will support this in the future.

In early 2018 the Spectre and Meltdown bugs came to light. To combat these, a patch called retpoline was deployed. Retpoline does not have an equal number of `call` and `ret` instructions. Specifically, retpoline utilizes the following instruction sequence: `push` followed by `ret`. This breaks a default shadow stacks, even Intel CET.

## No Support Planned

### Self Modifying code

DrShadowStack will not support this.

If a program modifies it's own code as it runs, DrShadowStack will (likely) not work for it, as it also alter's the programs code. Furthermore, if the program alters its own code, it is very possibly it will violate our assumptions about the number of `call` and `ret` instructions.

### Misuse of vfork

DrShadowStack will not support this.

If a program violates the defined use of `vfork`, DrShadowStack will (likely) not work for it, as the child process will be altering the internal state of the parent process, potentially violating our assumptions about the number of `call` and `ret` instructions.