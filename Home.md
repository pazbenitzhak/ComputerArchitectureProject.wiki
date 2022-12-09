Welcome to the ComputerArchitectureProject wiki!

Modules needed:

Clock - in charge of incrementing the clock value and saving it

Instructions - in charge of parsing the instructions from the file and saving them in a linked-list. The instructions would be read from the memin.txt file and saved in an array of length number-of-instructions. We would keep an indexing mechanism to keep the Instruction Queue at 16 instructions at most.
We need a function that would translate each instruction to the desired action (convert from hexa).
For each instruction we'll save: instruction(HEXA) pc unit cycle issued cycle read operands cycle execute end cycle write result.
For that we'll create a struct with each field saving the relevant value. We'll create a function for reading and writing each field. When exiting the program, we'll write the relevant data into the traceinst.txt file by the order of the linked-list.

Units - in charge of initializing the units from cfg.txt file, updating them. There would be a function that would initialize the units when the run starts and before starting to execute the instructions. It should save the units by type. For each type we should do the following: unit name, busy, dest, s0, s1, 
We'll implement it by using a struct containing the above fields. For each unit type, we'll keep the units in an array.
For all Qj, Qk, a check will be performed each cycle with the register results status array (length 16). So we'll save this array within the Registers module.
For all Rj, Rk we'll save an array[16] of ints/booleans from which we'll receive the information about the registers.
We think that there is no need to save the opcode since for each unit there is only one type of instruction optional (and thus opcode).
We also need to save a variable for the index of the desired trace unit, and a function that would write each the information correctly to traceunit.txt (maybe part of a larger UpdateUnits function).

Memory - will save all memory -> Int32 array [4096]. It will keep the memory variable and have write and read operations.

Registers - 16 Floating Point registers. Each one is 32-bit floating point so MSB is the sign bit, the 8 the right to its right are exponent and the remaining 23 are 'mentissa'. Will also contain the register results status array (length 16).


For representing the data we'll use C's float data structure, as it fits the project's demands.
Useful resources: https://www.cs.yale.edu/homes/aspnes/pinewiki/C(2f)FloatingPoint.html

https://www.tutorialspoint.com/float-and-double-in-c
