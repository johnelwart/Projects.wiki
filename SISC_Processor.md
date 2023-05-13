[Home](Home)

## Contents
* [Part 1](#Part-1)
  * [Datapath Schematic](#Part-One-Datapath-Schematic)
  * [Part Description](#Part-One-Description)
  * [Testing and Simulation](#Part-One-Testing-and-Simulation)
* [Part 2](#Part-2)
  * [Datapath Schematic](#Part-Two-Datapath-Schematic)
  * [Part Description](#Part-Two-Description)
  * [Testing and Simulation](#Part-Two-Testing-and-Simulation)
* [Part 3](#Part-3)
  * [Datapath Schematic](#Part-Three-Datapath-Schematic)
  * [Part Description](#Part-Three-Description)
  * [Testing and Simulation](#Part-Three-Testing-and-Simulation)
* [Source Code](#Source-Code)

## Processor Specifications
| Characteristic | Value |
| -------------- | ----- |
| Word length    | 32 bit |
| Bit ordering   | little endian |
| General purpose registers | 16 x 32 bits |
| Program Counter | 16 bits |
|Instruction/data space| 2^16 = 64 kilo-words = 64KW|
|Addressing resolution|32 bit word|
|byte ordering|little endian|
|instruction set| LOAD/STORE architecture|
|Register operand length| 32 bit|
|Immediate operand length| 16 bit|
|Clock rate | 1 cycle/10ns = 100MHz|
|Cycles per instruction| 5 CPI|
| Addressing modes| immediate<br>register-direct<br>register-indirect<br>index<br>absolute<br>auto pre-increment<br>auto post-decrement|

# Part 1
## Part One Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/155803428-d9b5149c-308b-4976-add4-8ebfafc42d00.png)

## Part One Description
We were given the code for the alu, control unit, 4 bit output mux, 32 bit mux, register file, and status register by the instructor. In the sisc file we had to create wires to represent signals between components that arent declared as inputs or outputs already as well as instantiate all the components and define all the inputs and outputs of that specific component based off of its module declaration.

## Part One Testing and Simulation
Below is a screenshot of the waveform generated when simulating the project in ModelSim. The [test bench file](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/sisc_tb_p1.v) tests all the arithmetic operations including:
* ADI - Add immediate to a register
* ADD - Add the contents of two registers
* SUB - Subtract the contents of two registers
* XOR - Exclusive OR
* NOT - Complement
* OR - Logical OR
* AND - Logical AND
* SHL - Shift register contents left
* SHR - Shift register contents right
* RTL - Rotate register contents left
* RTR - Rotate register contents right
* NOP - No Operation

After testing the ALU instructions, It then uses the same instructions to test the status code generation. After both stages there are tests to see if the registers used are at the values that they should be at. The [transcript.txt](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/transcript.txt) shows our result that we got from simulating our project that matches what the register values should be in the end.

![](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%201/waveOutput.PNG)

# Part 2
## Part Two Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/156865073-84c6cbc0-22bd-4510-8e0e-1a91beeced8e.png)

## Part Two Description
In this part we are given the code for the program counter, branch logic, instruction memory, and instruction register by the instructor. In the sisc.v file we have to create wires in between components that wernt already present from part 1 and instantiate all the new components and use the wires to define all the inputs and outputs of that component. In the ctrl.v file we also have to generate default signals for RB_SEL, BR_SEL, PC_RST, PC_WRITE, PC_SEL, and IR_LOAD added in part 2 and implement the new instruction fetch and the branch instructions including:

### Logical positive branches - Branch is taken if any of the CC bits and corresponding status register bits are high
* BRA - Absolute address
* BRR - Relative address
### Logical negative branches - Branch is not taken if any of the CC bits and corresponding status register bits are high
* BNE - Absolute address
* BNR - Relative address

## Part Two Testing and Simulation
In this part, the [test bench file](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%202/sisc_tb_p2.v) only generates the clock and reset signals. When the reset signal is set to high it resets the program counter to 0. When simulating, the file [imem.data](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Data%20Files/Part%202/imem.data) is used. In this file the same ALU operations are present as they were in the part 1 test bench file to make sure the new additions in part 2 did not break their functionality as well as a short sequence of code to test the new branching instructions implemented in part 2. After the code sequence is executed, there is a table of what the contents of the registers should be after the simulation to compare with what showed up in the [transcript.txt](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%202/transcript.txt) for this parts simulation. Below is the waveform generated by the simulation which shows the clock signal and the reset signal.

![](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%202/waveOutput.PNG)

# Part 3
## Part Three Datapath Schematic
![image](https://user-images.githubusercontent.com/83149412/163062375-af076e36-e3a9-49fa-8f02-8acd25358b55.png)

## Part Three Description
The two goals of this part include completing the data path by adding the data memory and adding support for load and store instructions to the control unit. The second is writing a machine language program to implement 32 bit multiplication. We were given the code for the data memory and 16 bit multiplexer to complete the SISC datapath and two .data files that are used to test the multiplication program and another .data file to test the part 1 and 2 instructions as well as the new instructions for part 3 including:
* LDX - Load Indirect
* LDA - Load accumulator
* STX - Store Indirect
* STA - Store accumulator


## Part Three Testing and Simulation
For this part, the [test bench file](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%203/sisc_tb_p3.v) is virtually the same as part 2. There is also an [imem.data](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Data%20Files/Part%203/imem.data) that tests all the previous instructions and also the new load and store instructions that were just implemented in this part. When we simulated this part, we looked at the expected register values in the imem file and compare them to the values displayed in the [transcript](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%203/MemTranscript.txt) on ModelSim. For the multiplication program, we modified the [mult_prog.data](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Data%20Files/Part%203/mult_prog.data) file to store the machine language instructions based off the [assembly code](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%203/Multiplication.txt) that we wrote to implement the multiplication. We also stored values in the [mult_data.data](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Data%20Files/Part%203/mult_data.data) that were loaded into the program from the data memory. To simulate this, we needed to change the instruction memory file to open the mult_prog file instead of imem and we also needed to change the data memory file to open the mult_data file. The steps afterwards were identical to simulating imem.data and we had the expected values that we should get out of the multiplication to compare to our [transcript](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%203/Transcript.txt).

To convert my assembly language code to machine code, I used the guidelines our instructor gave us for this Instruction Set Architecture shown below

![image](https://user-images.githubusercontent.com/83149412/202350451-e8da0ead-7066-4212-a1fb-bdc18bd641b8.png)

| Instruction | Operation | Format | Opcode | MM/CC | Function |
|:-----------:|-----------|:------:|:------:|:-----:|:--------:|
|NOP|None|3|0b0000 / 0x0|N/A|N/A|
|ADI|Rd ← Rs + (sign ext.) imm|2|0b1000 / 0x8|0b1000 / 0x8|N/A|
|ADD|Rd ← Rs + Rt|1|0b1000 / 0x8|0b0000 / 0x0|0b0001 / 0x1|
|SUB|Rd ← Rs – Rt|1|0b1000 / 0x8|0b0000 / 0x0|0b0010 / 0x2|
|NOT|Rd ← ~Rs|1|0b1000 / 0x8|0b0000 / 0x0|0b0100 / 0x4|
|OR|Rd ← Rs ∨ Rt|1|0b1000 / 0x8|0b0000 / 0x0|0b0101 / 0x5|
|AND|Rd ← Rs ∧ Rt|1|0b1000 / 0x8|0b0000 / 0x0|0b0110 / 0x6|
|XOR|Rd ← Rs ⊕ Rt|1|0b1000 / 0x8|0b0000 / 0x0|0b0111/ 0x7|
|RTR|Rd ← Rs ⋗ [Rt]|1|0b1000 / 0x8|0b0000 / 0x0|0b1000 / 0x8|
|RTL|Rd ← Rs ⋖ [Rt]|1|0b1000 / 0x8|0b0000 / 0x0|0b1001 / 0x9|
|SHR|Rd ← Rs >> [Rt]|1|0b1000 / 0x8|0b0000 / 0x0|0b1010 / 0xA|
|SHL|Rd ← Rs << [Rt]|1|0b1000 / 0x8|0b0000 / 0x0|0b1011 /0xB|
|BRA|PC ← target (if taken)|3|0x4|CC|N/A|
|BRR|PC ← (PC+1) + offset (if taken)|3|0x5|CC|N/A|
|BNE|PC ← target (if taken)|3|0x6|CC|N/A|
|BNR|PC ← (PC+1) + offset (if taken)|3|0x7|CC|N/A|
|LDX|Rd ← Mem[Rs + imm]|2|0b0001 / 0x1|0b1000 / 0x8|N/A|
|LDA|Rd ← Mem[imm]|2|0b0001 / 0x1|0b0000 / 0x0|N/A|
|LDP|Rd ← Mem[Rs + imm]<br>Rs ← Rs + imm|2|0b0001 / 0x1|0b1001 / 0x9|N/A|
|LDR|Rd ← Mem[Rs]<br>Rs ← Rs + imm|2|0b0001 / 0x1|0b0001 / 0x1|N/A|
|STX|Mem[Rs + imm] ← Rd|2|0b0010 / 0x2|0b1000 / 0x8|N/A|
|STA|Mem[imm] ← Rd|2|0b0010 / 0x2|0b0000 / 0x0|N/A|
|STP|Mem[Rs + imm] ← Rd<br>Rs ← Rs + imm|2|0b0010 / 0x2|0b1001 / 0x9|N/A|
|STR|Mem[Rs] ← Rd<br>Rs ← Rs + imm|2|0b0010 / 0x2|0b0001 / 0x1|N/A|
|SWP|Rs ← Rd<br>Rd ← Rs|2|0b0011 / 0x3|N/A|N/A|
|HLT|Execution stops|3|0b1111 / 0xF|N/A|N/A|

<br><br>

![](https://github.com/johnelwart/Projects/blob/main/Computer%20Architecture%20Project/Simulation%20Results/Part%203/waveOutput.PNG)

# Source Code
[Click here](https://github.com/johnelwart/Projects/tree/main/Computer%20Architecture%20Project)