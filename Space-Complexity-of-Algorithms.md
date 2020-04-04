## Space Complexity
Whenever a solution to a problem is written some memory is required to complete. For any algorithm memory may be used for the following:
* Variables (This include the constant values, temporary values)
* Program Instruction
* Execution

_Space complexity is the amount of memory used by the algorithm (including the input values to the algorithm) to execute and produce the result._

Sometime Auxiliary Space is confused with Space Complexity. But Auxiliary Space is the extra space or the temporary space used by the algorithm during it's execution.

**Space Complexity = Auxiliary Space + Input space**
## Memory Usage while Execution
While executing, algorithm uses memory space for three reasons:
* Instruction Space - It's the amount of memory used to save the compiled version of instructions.
* Environmental Stack - Sometimes an algorithm(function) may be called inside another algorithm(function). In such a situation, the current variables are pushed onto the system stack, where they wait for further execution and then the call to the inside algorithm(function) is made.

   For example, If a function A() calls function B() inside it, then all the variables of the function A() will get stored 
   on the system stack temporarily, while the function B() is called and executed inside the function A().
* Data Space - Amount of space used by the variables and constants.


> But while calculating the Space Complexity of any algorithm, we usually consider only Data Space and we neglect the Instruction Space and Environmental Stack.

## Calculating the Space Complexity
To calculate the actual space complexity we need to know the value of memory used by different type of datatype variables, which generally varies for different operating systems, but the method for calculating the space complexity remains the same.

* **1 byte** - bool, char, unsigned char, signed char, __int8	
* **2 bytes** - __int16, short, unsigned short, wchar_t, __wchar_t
* **4 bytes** - float, __int32, int, unsigned int, long, unsigned long	
* **8 bytes** - double, __int64, long double, long long	