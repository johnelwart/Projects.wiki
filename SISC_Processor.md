# Part 1
## Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/155803428-d9b5149c-308b-4976-add4-8ebfafc42d00.png)

## Part Description
We were given the code for the alu, control unit, 4 bit output mux, 32 bit mux, register file, and status register by the instructor. In the sisc file we had to create wires to represent signals between components that arent declared as inputs or outputs already as well as instantiate all the components and define all the inputs and outputs of that specific component based off of its module declaration.

# Part 2
## Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/156865073-84c6cbc0-22bd-4510-8e0e-1a91beeced8e.png)

## Part Description
In this part we are given the code for the program counter, branch logic, instruction memory, and instruction register by the instructor. In the sisc.v file we have to create wires in between components that wernt already present from part 1 and instantiate all the new components and use the wires to define all the inputs and outputs of that component. In the ctrl.v file we also have to generate default signals for RB_SEL, BR_SEL, PC_RST, PC_WRITE, PC_SEL, and IR_LOAD added in part 2 and implement the new instruction fetch and the branch instructions

## Source Code
[Click here](https://github.com/johnelwart/Projects/tree/main/Computer%20Architecture%20Project)