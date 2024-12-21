## Register Usage

- R0 is used for the return value of functions, as %rax;
- R1 is a callee-saved register, as %rbx;
- R2 is the third argument of a function, as %rdx;
- R3 is the second argument of a function, as %rsi;
- R4 is the first argument of a function, as %rdi;
- R5 is another callee-saved register, as %rbp;
- R6 is the stack pointer, as %rsp;
- R7 is for temperarorily store PC.

## User Space Usage

Memory from xF000 to xFDFF is reserved for User Stack. The top of the User Stack shall not exceed xF000. Library functions are loaded from xD000 to xEFFF. All code should be position-independent.

## Function vs. Subroutine

In this project, we are distinguishing functions and subroutines. Functions have their name in lowercase, while subroutines have their name in uppercase.