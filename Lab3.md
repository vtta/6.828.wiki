# Lab3

## Exercise 1

## Exercise 2

![elf linking view and execution view](assets/elf-linking-exec-view.png)

## Exercise 3

> > - Exceptions and interrupts are both "protected control transfers"
> > - *interrupt* is a protected control transfer that is caused by an asynchronous event usually external to the processor,
> > - *exception*, in contrast, is a protected control transfer caused synchronously by the currently running code
>
> 1. **The Interrupt Descriptor Table.** 
> 2. **The Task State Segment.** 
>    - Since "kernel mode" in JOS is privilege level 0 on the x86, the processor uses the `ESP0` and `SS0` fields of the TSS to define the kernel stack when entering kernel mode. JOS doesn't use any other TSS fields.

## Exercise 4

| Description | Interrupt Number | Return Address Points to Faulting Instruction | Exception Type | Error Code| Function That Can Generate the Exception | Extra Info |
| ----------- | :--------------: | :-------------------------------------------: | :------------: | :-------: | ---------------------------------------- | ------ |
| Divide error                |0 |YES |FAULT  |NO| DIV, IDIV ||
| Debug exceptions            |1 || TRAP/FAULT|NO| Any instruction | The exception handler can determine a trap or fault has occurred by examining DR6.  (Refer to Chapter 12.) |
| Breakpoint                  |3 |NO  |TRAP |NO| One-byte INT 3 ||
| Overflow                    |4 |NO  |TRAP |NO| INTO ||
| Bounds check                |5 |YES |FAULT|NO| BOUND ||
| Invalid opcode              |6 |YES |FAULT|NO| Any illegal instruction ||
| Coprocessor not available   |7 |YES |FAULT|NO| ESC, WAIT ||
| Double fault                |8 |YES |ABORT|YES| Any instruction that can generate an exception |Error code is always 0|
| Coprocessor Segment Overrun |9 |NO  |ABORT|NO| Any operand of an ESC instruction that wraps around the end of a segment. ||
| Invalid TSS                 |10|YES |FAULT|YES| JMP, CALL, IRET, any interrupt | An invalid-TSS fault is not restartable if it occurs during the processing of an external interrupt. |
| Segment not present         |11|YES |FAULT|YES| Any segment-register modifier ||
| Stack exception             |12|YES |FAULT|YES| Any memory reference thru SS ||
| General Protection          |13|YES |FAULT/ABORT|YES|  Any memory reference or code fetch | All GP faults are restartable. If the fault occurs while attempting to vector to the handler for an external interrupt, the interrupted program is restartable, but the interrupt may be lost. |
| Page fault                  |14|YES |FAULT|YES| Any memory reference or code fetch ||
| Coprocessor error           |16|YES |FAULT|NO| ESC, WAIT | Reported as a fault on the first ESC or WAIT instruction executed after the ESC instruction that caused the error. |
| Two-byte SW Interrupt       | 0-255 |NO|TRAP|NO| INT n ||

*This table is not complete, see Table 5-1 in intel's IA-32 manual for more. *

[A good article about CPL & DPL & RPL](https://stackoverflow.com/questions/36617718/difference-between-dpl-and-rpl-in-x86)

>  **Questions**

> 1. What is the purpose of having an individual handler function for each exception/interrupt? (i.e., if all exceptions/interrupts were delivered to the same handler, what feature that exists in the current implementation could not be provided?)
> 2. Did you have to do anything to make the `user/softint`program behave correctly? The grade script expects it to produce a general protection fault (trap 13), but `softint`'s code says `int $14`. *Why* should this produce interrupt vector 13? What happens if the kernel actually allows `softint`'s `int $14` instruction to invoke the kernel's page fault handler (which is interrupt vector 14)?

1. Handle different traps according the different stack content. 
   If use unified handler, we cannot use error code to determine the detail of a trap. 
2. It is correct. Because traps other than sys call has the DPL of 0, which cannot be invoked by user.  If kernel allows user program to invoke page fault handler, then user programs can enter kernel bypassing system call, and such programs can execute malicious code.



## Exercise 5

## Exercise 6

> **Questions**
>
> 1. The break point test case will either generate a break point exception or a general protection fault depending on how you initialized the break point entry in the IDT (i.e., your call to `SETGATE` from `trap_init`). Why? How do you need to set it up in order to get the breakpoint exception to work as specified above and what incorrect setup would cause it to trigger a general protection fault?
> 2. What do you think is the point of these mechanisms, particularly in light of what the `user/softint` test program does?

1. IDT entrys other than syscall has a DPL of 0, which cannot be invoked by user program will result in a general protection fault. Need to change the DPL of breakpoint trap to 3. 
2. To enhance the isolation between kernel and user program. 

## Exercise 9

Watch out this:

> If there is an error, set the 'user_mem_check_addr' variable to the first erroneous virtual address.

