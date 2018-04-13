DrShadowStack is only assured to run given the following requirements have been met:
1. The requirements of the dependencies are met.
2. The system architecture is in the x86 or x86\_64 families.
	+ Specifically, DynamoRIO must be able to read the instruction pointer extract the return address of a `ret` instruction.
3. The operating system is in the linux family
	+ Specifically, the only system calls that increase the number of thread / process unique TIDs are
		1. fork
		1. clone
		1. vfork
4. None of the [unsupported shadow stack exceptions](https://github.com/zwimer/DrShadowStack/wiki/Exceptions) occur within the program.
5. The program does not change its own process group. This is used my the program to kill all processes on a mismatch.