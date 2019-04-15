# Lab1

## ENV

### i386-jos-elf toolchain

```shell
brew tap liudangyi/i386-jos-elf-gcc
brew install i386-jos-elf-gcc i386-jos-elf-gdb
```

Add `GCCPREFIX='i386-jos-elf-'` to `conf/lab.mk`

## Exercise 3

> - At what point does the processor start executing 32-bit code? What exactly causes the switch from 16- to 32-bit mode?

Start executing 32-bit code after `ljmp $0x8,$0x7c32`

```assembly
[   0:7c23] => 0x7c23:  mov    %cr0,%eax
0x00007c23 in ?? ()
(gdb)
[   0:7c26] => 0x7c26:  or     $0x1,%eax
0x00007c26 in ?? ()
(gdb)
[   0:7c2a] => 0x7c2a:  mov    %eax,%cr0
0x00007c2a in ?? ()
(gdb)
[   0:7c2d] => 0x7c2d:  ljmp   $0x8,$0x7c32
0x00007c2d in ?? ()
(gdb)
The target architecture is assumed to be i386
=> 0x7c32:      mov    $0x10,%ax
0x00007c32 in ?? ()
(gdb)
```

Enabling `PE` flag in `CR0` caused the switch.

![cr0](assets/cr0.png)



> - What is the *last* instruction of the boot loader executed, and what is the *first* instruction of the kernel it just loaded?

Last instruction is `call 0x10018`, which calls the kernel entry from the ELF file header. 

```assembly
(gdb) c
Continuing.
=> 0x7d63:      call   *0x10018

Breakpoint 2, 0x00007d63 in ?? ()
(gdb) si
=> 0x10000c:    movw   $0x1234,0x472
0x0010000c in ?? ()
(gdb)

```

```assembly
// call the entry point from the ELF header
// note: does not return!
((void (*)(void)) (elfhdr->e_entry))();
  7d63:	ff 15 18 00 01 00    	call   *0x10018
```

First instruction of the kernel is `movw $0x1234,0x472`



> - *Where* is the first instruction of the kernel?

At `0x10000c`

```assembly
.globl entry
entry:
		movw	$0x1234,0x472		# warm boot
...
f010000c <entry>:
f010000c:		66 c7 05 72 04 00 00		movw   $0x1234,0x472
```



> - How does the boot loader decide how many sectors it must read in order to fetch the entire kernel from disk? Where does it find this information?

Through `e_phnum` field in the ELF file header and `p_memsz` in the ELF program header.

![Elf-layout](assets/Elf-layout.png)

```c
// load each program segment (ignores ph flags)
ph = (struct Proghdr *) ((uint8_t *) ELFHDR + ELFHDR->e_phoff);
eph = ph + ELFHDR->e_phnum;
for (; ph < eph; ph++)
        // p_pa is the load address of this segment (as well
        // as the physical address)
        readseg(ph->p_pa, ph->p_memsz, ph->p_offset);
```



## Exercise 4

```c
c = (int *) ((char *) c + 1);
*c = 500;
printf("5: a[0] = %d, a[1] = %d, a[2] = %d, a[3] = %d\n",
       a[0], a[1], a[2], a[3]);
```

```shell
1: a = 0x7ffeee89b790, b = 0x7fe810c02ab0, c = 0x7ffeee89b7e0
2: a[0] = 200, a[1] = 101, a[2] = 102, a[3] = 103
3: a[0] = 200, a[1] = 300, a[2] = 301, a[3] = 302
4: a[0] = 200, a[1] = 400, a[2] = 301, a[3] = 302
5: a[0] = 200, a[1] = 128144, a[2] = 256, a[3] = 302
6: a = 0x7ffeee89b790, b = 0x7ffeee89b794, c = 0x7ffeee89b791
```

In `4` , `a[1] = 0x190`. In `5`, pointer `c` give value 500  to the integer starting from the second byte of `a[1]`, which is` 0x0000_01F4`. Along with the first byte is `0x1F490` which is `128144` in decimal.

The lowest 4 bits of `a[2]` is overwritten by the value `0x00`



## Exercise 5

 [This link](<https://www.glamenv-septzen.net/en/view/6>) says:

> BIOS developer team decided 0x7C00 because: 
>
> 1. They wanted to leave as much room as possible for the OS to load itself within the 32KiB.
> 2. 8086/8088 used 0x0 - 0x3FF for interrupts vector, and BIOS data area was after it.
> 3. The boot sector was 512 bytes, and stack/data area for boot program needed more 512 bytes.
> 4. So, 0x7C00, the last 1024B of 32KiB was chosen.



> identify the first instruction that would "break" or otherwise do the wrong thing if you were to get the boot loader's link address wrong. 

It would be `ljmp $PROT_MODE_CSEG, $protcseg`

Results of  0x7c00 -> 0x7b00

```shell
(gdb) b * 0x7c00
Breakpoint 1 at 0x7c00
(gdb) c
Continuing.
[   0:7c00] => 0x7c00:  cli

Breakpoint 1, 0x00007c00 in ?? ()
(gdb)
Continuing.

Program received signal SIGTRAP, Trace/breakpoint trap.
[   0:7c2d] => 0x7c2d:  ljmp   $0x8,$0x7b32
0x00007c2d in ?? ()
(gdb)

```

```shell
Triple fault.  Halting for inspection via QEMU monitor.

```



## Exercise 6

> Examine the 8 words of memory at 0x00100000 at the point the BIOS enters the boot loader, and then again at the point the boot loader enters the kernel. Why are they different? What is there at the second breakpoint?

```
+------------------+  <- 0xFFFFFFFF (4GB)
|      32-bit      |
|  memory mapped   |
|     devices      |
|                  |
/\/\/\/\/\/\/\/\/\/\

/\/\/\/\/\/\/\/\/\/\
|                  |
|      Unused      |
|                  |
+------------------+  <- depends on amount of RAM
|                  |
|                  |
| Extended Memory  |
|                  |
|                  |
+------------------+  <- 0x00100000 (1MB)
|     BIOS ROM     |
+------------------+  <- 0x000F0000 (960KB)
|  16-bit devices, |
|  expansion ROMs  |
+------------------+  <- 0x000C0000 (768KB)
|   VGA Display    |
+------------------+  <- 0x000A0000 (640KB)
|                  |
|    Low Memory    |
|                  |
+------------------+  <- 0x00000000

```

When entered bootloader CPU is in real mode, there would be nothing above 64KiB.

When entered kernel, there are instructions.

```assembly
(gdb) x/16xi 0x00100000
   0x100000:    add    0x1bad(%eax),%dh
   0x100006:    add    %al,(%eax)
   0x100008:    decb   0x52(%edi)
   0x10000b:    in     $0x66,%al
   0x10000d:    movl   $0xb81234,0x472
   0x100017:    jo     0x10002a
   0x100019:    add    %cl,(%edi)
   0x10001b:    and    %al,%bl
   0x10001d:    mov    %cr0,%eax
   0x100020:    or     $0x80010001,%eax
   0x100025:    mov    %eax,%cr0
   0x100028:    mov    $0xf010002f,%eax
   0x10002d:    jmp    *%eax
   0x10002f:    mov    $0x0,%ebp
   0x100034:    mov    $0xf0117000,%esp
   0x100039:    call   0x10009d

```



## Exercise 7

> Use QEMU and GDB to trace into the JOS kernel and stop at the `movl %eax, %cr0`. Examine memory at 0x00100000 and at 0xf0100000. Now, single step over that instruction using the stepi GDB command. Again, examine memory at 0x00100000 and at 0xf0100000.

```assembly
(gdb)
=> 0x100025:    mov    %eax,%cr0
0x00100025 in ?? ()
(gdb) x/16lx 0x00100000
0x100000:       0x1badb002      0x00000000      0xe4524ffe      0x7205c766
0x100010:       0x34000004      0x7000b812      0x220f0011      0xc0200fd8
0x100020:       0x0100010d      0xc0220f80      0x10002fb8      0xbde0fff0
0x100030:       0x00000000      0x117000bc      0x005fe8f0      0xfeeb0000
(gdb) x/16lx 0xf0100000
0xf0100000 <_start+4026531828>: 0x00000000      0x00000000      0x00000000      0x00000000
0xf0100010 <entry+4>:   0x00000000      0x00000000      0x00000000      0x00000000
0xf0100020 <entry+20>:  0x00000000      0x00000000      0x00000000      0x00000000
0xf0100030 <relocated+1>:       0x00000000      0x00000000      0x00000000      0x00000000
(gdb) x/16i 0x00100000
   0x100000:    add    0x1bad(%eax),%dh
   0x100006:    add    %al,(%eax)
   0x100008:    decb   0x52(%edi)
   0x10000b:    in     $0x66,%al
   0x10000d:    movl   $0xb81234,0x472
   0x100017:    jo     0x10002a
   0x100019:    add    %cl,(%edi)
   0x10001b:    and    %al,%bl
   0x10001d:    mov    %cr0,%eax
   0x100020:    or     $0x80010001,%eax
=> 0x100025:    mov    %eax,%cr0
   0x100028:    mov    $0xf010002f,%eax
   0x10002d:    jmp    *%eax
   0x10002f:    mov    $0x0,%ebp
   0x100034:    mov    $0xf0117000,%esp
   0x100039:    call   0x10009d
(gdb) si
=> 0x100028:    mov    $0xf010002f,%eax
0x00100028 in ?? ()
(gdb) x/16lx 0x00100000
0x100000:       0x1badb002      0x00000000      0xe4524ffe      0x7205c766
0x100010:       0x34000004      0x7000b812      0x220f0011      0xc0200fd8
0x100020:       0x0100010d      0xc0220f80      0x10002fb8      0xbde0fff0
0x100030:       0x00000000      0x117000bc      0x005fe8f0      0xfeeb0000
(gdb) x/16lx 0xf0100000
0xf0100000 <_start+4026531828>: 0x1badb002      0x00000000      0xe4524ffe      0x7205c766
0xf0100010 <entry+4>:   0x34000004      0x7000b812      0x220f0011      0xc0200fd8
0xf0100020 <entry+20>:  0x0100010d      0xc0220f80      0x10002fb8      0xbde0fff0
0xf0100030 <relocated+1>:       0x00000000      0x117000bc      0x005fe8f0      0xfeeb0000

```



> What is the first instruction *after* the new mapping is established that would fail to work properly if the mapping weren't in place?

`jmp *%eax` would fail, due to nothing would be above `0x0f00_0000`

```assembly
	# Now paging is enabled, but we're still running at a low EIP
	# (why is this okay?).  Jump up above KERNBASE before entering
	# C code.
	mov	$relocated, %eax
f0100028:	b8 2f 00 10 f0       	mov    $0xf010002f,%eax
	jmp	*%eax
f010002d:	ff e0                	jmp    *%eax

```



## Exercise 8



### kern/console.c

#### Serial Port

[Serial ports references](<https://wiki.osdev.org/Serial_Ports>)

| COM Port | IO Port |
| -------- | ------- |
| COM1     | 0x3F8   |
| COM2     | 0x2F8   |
| COM3     | 0x3E8   |
| COM4     | 0x2E8   |

| Marco                | I/O         | IO Port Offset | Setting of DLAB [^1] | Register mapped to this port                                 |
| -------------------- | ----------- | -------------- | -------------------- | ------------------------------------------------------------ |
| COM_RX<br />COM_TX   | In<br />Out | +0             | 0                    | Data register. Reading this registers read from the Receive buffer. Writing to this register writes to the Transmit buffer. |
| COM_IER              | Out         | +1             | 0                    | Interrupt Enable Register.                                   |
| COM_DLL              | Out         | +0             | 1                    | With DLAB set to 1, this is the least significant byte of the divisor value for setting the baud rate. |
| COM_DLM              | Out         | +1             | 1                    | With DLAB set to 1, this is the most significant byte of the divisor value. |
| COM_IIR<br />COM_FCR | In<br />Out | +2             | -                    | Interrupt Identification <br /> FIFO control registers       |
| COM_LCR              | Out         | +3             | -                    | Line Control Register. The most significant bit of this register is the DLAB. |
| COM_MCR              | Out         | +4             | -                    | Modem Control Register.                                      |
| COM_LSR              | In          | +5             | -                    | Line Status Register.                                        |
|                      |             | +6             | -                    | Modem Status Register.                                       |
|                      |             | +7             | -                    | Scratch Register.                                            |

[^1]: Divisor Latch Access Bit. The DLAB bit only affects port offsets 0 and 1, the other offsets ignore this setting.

To set the divisor to the controller:

1. Set the most significant bit of the Line Control Register. This is the DLAB bit, and allows access to the divisor registers.
2. Send the least significant byte of the divisor value to [PORT + 0].
3. Send the most significant byte of the divisor value to [PORT + 1].
4. Clear the most significant bit of the Line Control Register.

```c
static void
serial_init(void)
{
	// Turn off the FIFO
	outb(COM1+COM_FCR, 0);

	// Set speed; requires DLAB latch
  // Enable DLAB
	outb(COM1+COM_LCR, COM_LCR_DLAB);
  // The serial controller (UART) has an internal clock 
  // which runs at 115200 ticks per second and a 
  // clock divisor which is used to control the baud rate. 
  // Set baud rate to 9600 (divisor = 115200 / 9600)
	outb(COM1+COM_DLL, (uint8_t) (115200 / 9600));
  // Set divisor high byte to 0
 	outb(COM1+COM_DLM, 0);

	// 8 data bits, 1 stop bit, parity off; turn off DLAB latch
	outb(COM1+COM_LCR, COM_LCR_WLEN8 & ~COM_LCR_DLAB);

	// No modem controls
	outb(COM1+COM_MCR, 0);
	// Enable rcv interrupts
	outb(COM1+COM_IER, COM_IER_RDI);

	// Clear any preexisting overrun indications and interrupts
	// Serial port doesn't exist if COM_LSR returns 0xFF
	serial_exists = (inb(COM1+COM_LSR) != 0xFF);
	(void) inb(COM1+COM_IIR);
	(void) inb(COM1+COM_RX);

}

```

#### CGA/VGA

[MC6845](<https://en.wikipedia.org/wiki/Motorola_6845>)

[CGA](<https://pdos.csail.mit.edu/6.828/2018/readings/hardware/vgadoc/CGA.TXT>)

```
3D4h (W): Index register.
          The value written to this register selects which of the data
          registers will be accessed at 3D5h.
          
3D4h index 00h (W): Horizontal Total Register
Bit 0-7  Number of characters (-1) in a scan line incl. retrace.
Note: this register is Read/Write on the CT82c425/6.

3D4h index 01h (W): Horizontal Displayed Register
Bit 0-7  Number of characters (-1) displayed during a scan line.
Note: this register is Read/Write on the CT82c425/6.

3D4h index 0Eh (W): Cursor Location High Register
Bit 0-5  The upper 6 bits of the address of the start of the cursor.
         The lower 8 bits are in index 0Fh.
Note: this register is Read/Write on the CT82c425/6.

3D4h index 0Fh (W): Cursor Location Low Register
Bit 0-7  The lower 8 bits of the address of the start of the cursor.
         The upper 6 bits are in index 0Eh.
Note: this register is Read/Write on the CT82c425/6.

```

`crt_pos` is the position of the char that's gonna be written

`\n` is actually `\n\r`

`\t` is 5 spaces???

#### keyboard



#### Questions

> Explain the interface between `printf.c` and `console.c`. Specifically, what function does `console.c`export? How is this function used by `printf.c`?

```c
console.c

	void cputchar(int c)  // <-export

		static void cons_putc(c)

			static void serial_putc(int c)

			static void lpt_putc(int c)

			static void cga_putc(int c)

	int getchar(void) // <-export

	int iscons(int fdnum) // <-export


print.c

	static void putch(int ch, int *cnt)

		cputchar

			vprintfmt

	int vcprintf(const char *fmt, va_list ap)

		vprintfmt

	int cprintf(const char *fmt, ...)

		vcprintf

			vprintfmt
P

```

`printf.c` use `cputchar` via calling in`putch`

> Explain the following from `console.c`:
>
> ```c
> 1      if (crt_pos >= CRT_SIZE) {
> 2              int i;
> 3              memmove(crt_buf, crt_buf + CRT_COLS, (CRT_SIZE - CRT_COLS) * sizeof(uint16_t));
> 4              for (i = CRT_SIZE - CRT_COLS; i < CRT_SIZE; i++)
> 5                      crt_buf[i] = 0x0700 | ' ';
> 6              crt_pos -= CRT_COLS;
> 7      }
> 
> ```

If current cursor position is about to move out of the screen, scroll down a row. `0x0700` stands for black and white color schema.

> Trace the execution of the following code step-by-step:
>
> ```c
> int x = 1, y = 3, z = 4;
> cprintf("x %d, y %x, z %d\n", x, y, z);
> 
> ```
>
> - In the call to `cprintf()`, to what does `fmt` point? To what does `ap` point?
> - List (in order of execution) each call to `cons_putc`, `va_arg`, and `vcprintf`. For `cons_putc`, list its argument as well. For `va_arg`, list what `ap` points to before and after the call. For `vcprintf` list the values of its two arguments.

Add code above  below `cprintf("6828 decimal is %o octal!\n", 6828);` in `init.c`

![stack](assets/lab1ex8q3-stack.jpg)

So, `fmt` points to the constant string, ap points to x.

[About the `va_*` functions](<https://www.ibm.com/developerworks/cn/linux/l-va/index.html>)



> Run the following code.
>
> ```c
>  unsigned int i = 0x00646c72;
>  cprintf("H%x Wo%s", 57616, &i);
> 
> ```
>
> - What is the output? Explain how this output is arrived at in the step-by-step manner of the previous exercise. 
> - The output depends on that fact that the x86 is little-endian. If the x86 were instead big-endian what would you set `i` to in order to yield the same output? Would you need to change `57616` to a different value?

Output: `He110 World`

`57616` = `0xe110`

`0x00646c72` is treated as string.

![](assets/lab1ex8q4-va_arg.png)

> In the following code, what is going to be printed after 'y='? (note: the answer is not a specific value.) Why does this happen?
>
> ```
>  cprintf("x=%d y=%d", 3);
> 
> ```

It's gonna be the int value of 4 bytes on the stack right after `3`.

Reversing the order of parameters should be fine.😏



## Challenge



## Exercise 9

> Determine where the kernel initializes its stack, and exactly where in memory its stack is located. How does the kernel reserve space for its stack? And at which "end" of this reserved area is the stack pointer initialized to point to?

Initialize stack before call `i386_init`, stack top is located at 0xf0117000

```assembly
	# Clear the frame pointer register (EBP)
	# so that once we get into debugging C code,
	# stack backtraces will be terminated properly.
	movl	$0x0,%ebp			# nuke frame pointer

	# Set the stack pointer
	movl	$(bootstacktop),%esp
	
	# now to C code
	call	i386_init

	# Should never get here, but in case we do, just spin.
spin:	jmp	spin


.data
###################################################################
# boot stack
###################################################################
	.p2align	PGSHIFT		# force page alignment
	.globl		bootstack
bootstack:
	.space		KSTKSIZE
	.globl		bootstacktop   
bootstacktop:

```

```assembly
   # Set the stack pointer¬
   movl			$(bootstacktop),%esp
f0100034:		bc 00 70 11 f0				mov    $0xf0117000,%esp

```

## Exercise 10

> How many 32-bit words does each recursive nesting level of `test_backtrace` push on the stack, and what are those words?

The difference between two levels of `esp` is  `0x20`

First value after `esp` is the return address of caller, arguments begin at the second value after `esp`

```assembly
(gdb) b *0xf0100040
Breakpoint 1 at 0xf0100040: file kern/init.c, line 13.
(gdb) c
Continuing.
The target architecture is assumed to be i386
=> 0xf0100040 <test_backtrace>:	push   %ebp

Breakpoint 1, test_backtrace (x=5) at kern/init.c:13
13	{
(gdb) x/8lx 0xf0116fdc
0xf0116fdc:	0xf01000ea	0x00000005	0x00001aac	0x00000640
0xf0116fec:	0x00000000	0x00000000	0x00000000	0x00000000
(gdb) x/8lx 0xf0116ff8
0xf0116ff8:	0x00000000	0xf010003e	0x00118021	0x00000000
0xf0117008 <entry_pgdir+8>:	0x00000000	0x00000000	0x00000000	0x00000000
(gdb) c
Continuing.
=> 0xf0100040 <test_backtrace>:	push   %ebp

Breakpoint 1, test_backtrace (x=4) at kern/init.c:13
13	{
(gdb) x/8lx 0xf0116fbc
0xf0116fbc:	0xf0100069	0x00000004	0x00000005	0x00000000
0xf0116fcc:	0x00010074	0x00010074	0x00010074	0xf0116ff8
(gdb) x/8lx 0xf0116fd8
0xf0116fd8:	0xf0116ff8	0xf01000ea	0x00000005	0x00001aac
0xf0116fe8:	0x00000640	0x00000000	0x00000000	0x00000000
(gdb) c
Continuing.
=> 0xf0100040 <test_backtrace>:	push   %ebp

Breakpoint 1, test_backtrace (x=3) at kern/init.c:13
13	{
(gdb) x/8lx 0xf0116f9c
0xf0116f9c:	0xf0100069	0x00000003	0x00000004	0x00000000
0xf0116fac:	0x00000000	0x00000000	0x00000005	0xf0116fd8
(gdb) x/8lx 0xf0116fb8
0xf0116fb8:	0xf0116fd8	0xf0100069	0x00000004	0x00000005
0xf0116fc8:	0x00000000	0x00010074	0x00010074	0x00010074
(gdb) c
Continuing.
=> 0xf0100040 <test_backtrace>:	push   %ebp

Breakpoint 1, test_backtrace (x=2) at kern/init.c:13
13	{
(gdb) x/8lx 0xf0116f7c
0xf0116f7c:	0xf0100069	0x00000002	0x00000003	0xf0116fb8
0xf0116f8c:	0x00000000	0xf0100898	0x00000004	0xf0116fb8
(gdb) x/8lx 0xf0116f98
0xf0116f98:	0xf0116fb8	0xf0100069	0x00000003	0x00000004
0xf0116fa8:	0x00000000	0x00000000	0x00000000	0x00000005
```

```
(qemu) 6828 decimal is 15254 octal!

(qemu) info registers
EAX=00000000 EBX=00010074 ECX=000003d4 EDX=000003d5
ESI=00010074 EDI=00000000 EBP=f0116ff8 ESP=f0116fdc
EIP=f0100040 EFL=00000082 [--S----] CPL=0 II=0 A20=1 SMM=0 HLT=0
(qemu) entering test_backtrace 5

(qemu) info registers
EAX=00000004 EBX=00000005 ECX=000003d4 EDX=000003d5
ESI=00010074 EDI=00000000 EBP=f0116fd8 ESP=f0116fbc
EIP=f0100040 EFL=00000006 [-----P-] CPL=0 II=0 A20=1 SMM=0 HLT=0
(qemu) entering test_backtrace 4

(qemu) info registers
EAX=00000003 EBX=00000004 ECX=000003d4 EDX=000003d5
ESI=00010074 EDI=00000000 EBP=f0116fb8 ESP=f0116f9c
EIP=f0100040 EFL=00000002 [-------] CPL=0 II=0 A20=1 SMM=0 HLT=0
(qemu) entering test_backtrace 3

(qemu) info registers
EAX=00000002 EBX=00000003 ECX=000003d4 EDX=000003d5
ESI=00010074 EDI=00000000 EBP=f0116f98 ESP=f0116f7c
EIP=f0100040 EFL=00000006 [-----P-] CPL=0 II=0 A20=1 SMM=0 HLT=0
```

[A question on stackoverflowc](<https://stackoverflow.com/questions/6162142/how-to-generate-the-backtrace-by-looking-at-the-stack-values>) gives this:

```
          :           :
          +-----------+
          : alignment :
          +-----------+
12(%ebp)  |   arg2    |
          +-----------+
 8(%ebp)  |   arg1    |
          +-----------+
 4(%ebp)  |    ret    | -----> return address
          +-----------+
  (%ebp)  |    ebp    | -----> previous ebp
          +-----------+
-4(%ebp)  |  local1   | -----> local vars
          +-----------+
          : alignment :
          +-----------+
          :           :
```



## Exercise 12

