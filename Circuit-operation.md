# Synchronous circuit operation principle
![image](https://user-images.githubusercontent.com/30555080/213124211-73b3270d-a384-4405-8851-015e1bafb2cb.png)

The ICU module conducts all the necessary calculations. Each clock period it receives new instructions from the Text module, which receives an address from the program counter and can write or read data from RAM, whose content is filled using an I/O block. Each record in Text consists of 12 bits, 8 of them are used to address the memory in RAM, and 4 are allocated for instructions. Besides, it is possible to use "call" instructions, as than progr 

# Asynchronous variant
