Welcome to the ComputerArchitectureProject wiki!

Modules needed:

Clock - in charge of incrementing the clock value and saving it

Instructions - in charge of parsing the instructions from the file

Units - in charge of initializing the units from cfg.txt file, updating them. It should save the units by type. For each type we should the following: unit name, busy, dest, s0, s1, 
For all Qj, Qk, a check will be performed each cycle with the register results status array (length 16). So we'll save this array within the Registers module.
For all Rj, Rk we'll save an array[16] of ints/booleans from which we'll receive the information about the registers.
We think that there is no need to save the opcode since for each unit there is only one type of instruction optional (and thus opcode).
We also need to save a variable for the index of the desired trace unit, and a function that would write traceunit.txt each cycle the information correctly.

Memory - will save all memory -> Int32 array [4096]. It will keep the memory variable and have write and read operations.

Registers - 16 Floating Point registers. Each one is 32-bit floating point so MSB is the sign bit, the 8 the right to its right are exponent and the remaining 23 are 'mentissa'. Will also contain the register results status array (length 16).

Instructions - in charge of reading the instructions from the input file and saving them in an array (size 16). For each instruction we'll save: instruction(HEXA) pc unit cycle issued cycle read operands cycle execute end cycle write result
