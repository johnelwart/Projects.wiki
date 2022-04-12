# Part 1
## Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/155803428-d9b5149c-308b-4976-add4-8ebfafc42d00.png)

## Part Description
We were given the code for the alu, control unit, 4 bit output mux, 32 bit mux, register file, and status register by the instructor. In the sisc file we had to create wires to represent signals between components that arent declared as inputs or outputs already as well as instantiate all the components and define all the inputs and outputs of that specific component based off of its module declaration.

## Testing / Simulation
Below is a screenshot of the waveform generated when simulating the project in ModelSim. The [test bench file](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/sisc_tb_p1.v) tests all the arithmetic operations including:
* ADI - Add immediate to a register
* ADD - Add the contents of two registers
* SHL - Shift register contents left
* SUB - Subtract the contents of two registers
* SHR - Shift register contents right
* XOR - Exclusive OR
* NOT - Complement
* RTL - Rotate register contents left
* OR - Logical OR
* AND - Logical AND
* NOP - No Operation

After testing the ALU instructions, It then uses the same instructions to test the status code generation. After both stages there are tests to see if the registers used are at the values that they should be at. The [transcript.txt](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/transcript.txt) shows our result that we got from simulating our project that matches what the register values should be in the end.

![](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/waveOutput.PNG)

# Part 2
## Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/156865073-84c6cbc0-22bd-4510-8e0e-1a91beeced8e.png)

## Part Description
In this part we are given the code for the program counter, branch logic, instruction memory, and instruction register by the instructor. In the sisc.v file we have to create wires in between components that wernt already present from part 1 and instantiate all the new components and use the wires to define all the inputs and outputs of that component. In the ctrl.v file we also have to generate default signals for RB_SEL, BR_SEL, PC_RST, PC_WRITE, PC_SEL, and IR_LOAD added in part 2 and implement the new instruction fetch and the branch instructions

## Source Code
[Click here](https://github.com/johnelwart/Projects/tree/main/Computer%20Architecture%20Project)