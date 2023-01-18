# Synchronous circuit operation principle
![image](https://user-images.githubusercontent.com/30555080/213124211-73b3270d-a384-4405-8851-015e1bafb2cb.png)

The ICU module conducts all the necessary calculations. Each clock period it receives new instructions from the Text module, which receives an address from the program counter and can write or read data from RAM, whose content is filled using an I/O block. Each record in Text consists of 12 bits, 8 of them are used to address the memory in RAM, and 4 are allocated for instructions. Besides, it is possible to use "call" instructions, as than program counter receives a new counter value from 8 bits of the instruction contained in the Text component.

# Asynchronous variant
![image](https://user-images.githubusercontent.com/30555080/213266392-138041b8-7321-4cfe-b97e-7af7c5b18eed.png)

In the asynchronous variant of the circuit, the clock in each component is replaced with request and acknowledge signals. Their working principle is the following: when the component ends its operation, it sets the request signal to 1. The receiver observes this change, so it starts its operation, and sets acknowledge to 1. Then the first component sets the request to 0 and the receiver also drops acknowledge to 0. 

However, in our implementation, each request signal goes through D-trigger. That is because the tools we used don't provide the necessary tools to calculate each path's delays and correct them, for example by inserting some buffers. Here the problem arises, that the request signal can propagate faster, than the resulting data, which leads to circuit malfunction.

![image](https://user-images.githubusercontent.com/30555080/213266542-221a6232-4756-4be0-a279-fa0791587f7c.png)
