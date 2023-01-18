# Tools used
In this project, we were using Terasic DE10-Nano Kit as our FPGA board. Besides, we used Intel® Quartus® Prime Design Software (Quartus Lite edition) for development and Questa*-Intel® FPGA Edition Software for simulations. The project is written on SystemVerilog hardware description and hardware verification language.

# Project stages
1. Create a synchronous version of a processor with all necessary periphery.
2. Convert the synchronous version to asynchronous.

# First stage
MC14500B is a one-bit microprocessor, which is used for decision-making. Therefore for its work, it needs a few external devices, such as instructions memory, data memory, and a program counter. We implemented each of them in corresponding modules files - program_counter.sv and ram.sv. The MC14500B implementation is contained in icu.sv.

# Second stage
After the first stage, where the synchronous scheme should be implemented, the goal becomes to transform it into an asynchronous circuit. 