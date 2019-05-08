# Lab2

> new source files
>
> - `inc/memlayout.h`
> - `kern/pmap.c`
> - `kern/pmap.h`
> - `kern/kclock.h`
> - `kern/kclock.c`

> Pay particular attention to `memlayout.h` and `pmap.h`, since this lab requires you to use and understand many of the definitions they contain. 



## Exercise 1

A quotes from xv6book:

> There is a bootstrap problem: all of physical memory must be mapped in order for the allocator to initialize the free list, but creating a page table with those mappings involves allocating page-table pages. xv6 solves this problem by using a separate page allocator during entry, which allocates memory just after the end of the kernel’s data segment. This allocator does not support freeing and is limited by the 4 MB mapping in the entrypgdir, but that is sufficient to allocate the first kernel page table.

**But how to allocate memory?**

> ``` 
> 
>                  :              .               :
>                  |~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~| RW/--
>                  |                              | RW/--
>                  |   Remapped Physical Memory   | RW/--
>                  |                              | RW/--
> KERNBASE, ---->  +------------------------------+ 0xf0000000
> KSTACKTOP     |     CPU0's Kernel Stack      | RW/--  KSTKSIZE
>                  | - - - - - - - - - - - - - - -|
>                  |      Invalid Memory (*)      | --/--  KSTKGAP
>                  +------------------------------+
> ```

The address space we will use is right above the `KERNBASE` so we just increase the `nextfree` pointer by the step of `PGSIZE`.



> Where is the kernel in physical memory? Which pages are already in use for page tables and other data structures?

Kernel is right above physical address 1MB. Pages after kernel are used for `kern_pgdir` and  page info struct array `pages`.



## Exercise 2

## Exercise 3

> Assuming that the following JOS kernel code is correct, what type should variable `x`  have, `uintptr_t` or `physaddr_t`?
>
> ```c
>   mystery_t x;
>   char* value = return_a_pointer();
>   *value = 10;
>   x = (mystery_t) value;
> ```

Should be `uintptr_t`.



> In order to translate a physical address into a virtual address that the kernel can actually read and write, the kernel must add `0xf0000000` to the physical address to find its corresponding virtual address in the remapped region. You should use `KADDR(pa)` to do that addition.

> Reference Counting 
>
> - In general, this count should be equal to the number of times the physical page appears *below UTOP* in all page tables (the mappings above `UTOP` are mostly set up at boot time by the kernel and should never be freed, so there's no need to reference count them).
> - We'll also use it to keep track of the number of pointers we keep to the page directory pages and, in turn, of the number of references the page directories have to page table pages.
> - Be careful when using `page_alloc`. The page it returns will always have a reference count of 0, so `pp_ref` should be incremented as soon as you've done something with the returned page (like inserting it into a page table).

## Exercise 4

## Exercise 5

> The rules for signed-to-unsigned conversion say that the value is reduced modulo `UINT_MAX + 1`, so `-1` will convert to `UINT_MAX` (which is probably `0xffffffff` or `4294967295` if `unsigned int` is 32 bits).

When mapping memory of size `2^32 - KERNBASE` just use `-KERNBASE` as `size`. 



> What entries (rows) in the page directory have been filled in at this point? What addresses do they map and where do they point? In other words, fill out this table as much as possible:

| Entry | Base Virtual Address | Points to (logically):                                       |
| ----- | -------------------- | ------------------------------------------------------------ |
| 1023  | 0xFFC0 0000          | Page table for top 4MB of phys memory                        |
| 1022  | 0xFF80 0000          | ?                                                            |
| .     | ?                    | ?                                                            |
| 960   | 0xF000 0000          | Remapped Physical Memory (kernel)                            |
| 959   | 0xEFC0 0000          | CPU0's Kernel Stack <br />Invalid Memory <br />CPU1's Kernel Stack <br />Invalid Memory <br />(partially not yet mapped) |
| 958   | 0xEF80 0000          | Memory-mapped I/O (not yet mapped)                           |
| 957   | 0xEF40 0000          | Cur. Page Table (User R-) (not yet mapped)                   |
| 956   | 0xEF00 0000          | RO PAGES                                                     |
| 955   | 0xEEC0 0000          | RO ENVS (not yet mapped)                                     |
| .     | ?                    | ?                                                            |
| 2     | 0x0080 0000          | Program Data & Heap                                          |
| 1     | 0x0040 0000          | Empty Memory                                                 |
| 0     | 0x0000 0000          | Empty Memory                                                 |



> We have placed the kernel and user environment in the same address space. Why will user programs not be able to read or write the kernel's memory? What specific mechanisms protect the kernel memory?

Because of the protection mechanism, lower 3bits of a page table entry or page directory entry indicate the permission of a page or a page table.



> What is the maximum amount of physical memory that this operating system can support? Why?

2GB,`UPAGES` only has size `PTSIZE`, which is 4MB. A single page info is 8B, so 512K pages info structs mean 512K pages which can handle $$512K\times4KiB=2GiB$$ memory.  



> How much space overhead is there for managing memory, if we actually had the maximum amount of physical memory? How is this overhead broken down?

$$512K\times(4+4)+(2^{10}+1)\times4096=4MiB+2MiB+4KiB$$ 



> Revisit the page table setup in `kern/entry.S` and`kern/entrypgdir.c`. Immediately after we turn on paging, EIP is still a low number (a little over 1MB). At what point do we transition to running at an EIP above KERNBASE? What makes it possible for us to continue executing at a low EIP between when we enable paging and when we begin running at an EIP above KERNBASE? Why is this transition necessary?

Initially, the virtual address is mapped to the same physical address. 

```assembly
	# We haven't set up virtual memory yet, so we're running from
	# the physical address the boot loader loaded the kernel at: 1MB
	# (plus a few bytes).  However, the C code is linked to run at
	# KERNBASE+1MB.  Hence, we set up a trivial page directory that
	# translates virtual addresses [KERNBASE, KERNBASE+4MB) to
	# physical addresses [0, 4MB).  This 4MB region will be
	# sufficient until we set up our real page table in mem_init
	# in lab 2.

	# Load the physical address of entry_pgdir into cr3.  entry_pgdir
	# is defined in entrypgdir.c.
	movl	$(RELOC(entry_pgdir)), %eax
	movl	%eax, %cr3
	# Turn on paging.
	movl	%cr0, %eax
	orl	$(CR0_PE|CR0_PG|CR0_WP), %eax
	movl	%eax, %cr0

	# Now paging is enabled, but we're still running at a low EIP
	# (why is this okay?).  Jump up above KERNBASE before entering
	# C code.
	mov	$relocated, %eax
	jmp	*%eax
```

```c
// The entry.S page directory maps the first 4MB of physical memory
// starting at virtual address KERNBASE (that is, it maps virtual
// addresses [KERNBASE, KERNBASE+4MB) to physical addresses [0, 4MB)).
// We choose 4MB because that's how much we can map with one page
// table and it's enough to get us through early boot.  We also map
// virtual addresses [0, 4MB) to physical addresses [0, 4MB); this
// region is critical for a few instructions in entry.S and then we
// never use it again.
__attribute__((__aligned__(PGSIZE)))
pde_t entry_pgdir[NPDENTRIES] = {
	// Map VA's [0, 4MB) to PA's [0, 4MB)
	[0]
		= ((uintptr_t)entry_pgtable - KERNBASE) + PTE_P,
	// Map VA's [KERNBASE, KERNBASE+4MB) to PA's [0, 4MB)
	[KERNBASE>>PDXSHIFT]
		= ((uintptr_t)entry_pgtable - KERNBASE) + PTE_P + PTE_W
}
```



# Challenge 

```
Welcome to the JOS kernel monitor!
Type 'help' for a list of commands.
K> help
help - Display this list of commands
kerninfo - Display information about the kernel
backtrace - Display the stack backtrace
page - Display page mapping and set or clear flag bits
K> page
Usage:
    page show begin_address [end_address]
    page set virtual_address [G] [PS] [D] [A] [PCD] [PWT] [U] [W] [P]
    page clear virtual_address [G] [PS] [D] [A] [PCD] [PWT] [U] [W] [P]
Welcome to the JOS kernel monitor!
Type 'help' for a list of commands.
K> page show f0121000
VA       Entry    PA       Flags
f0121000 f03ff484 00121000 -------W
K> page show f0121000 f0124000
VA       Entry    PA       Flags
f0121000 f03ff484 00121000 -------W
f0122000 f03ff488 00122000 --DA---W
f0123000 f03ff48c 00123000 -------W
f0124000 f03ff490 00124000 -------W
K> page set f0121000 A U D
f0121000 f03ff484 --DA--UW
K> page show f0121000 f0124000
VA       Entry    PA       Flags
f0121000 f03ff484 00121000 --DA--UW
f0122000 f03ff488 00122000 --DA---W
f0123000 f03ff48c 00123000 -------W
f0124000 f03ff490 00124000 -------W
K> page clear f0121000 A U W
f0121000 f03ff484 --D-----
K> page show f0121000 f0124000
VA       Entry    PA       Flags
f0121000 f03ff484 00121000 --D-----
f0122000 f03ff488 00122000 --DA---W
f0123000 f03ff48c 00123000 -------W
f0124000 f03ff490 00124000 -------W
```

