[X86 Paravirtualised Memory Management](http://wiki.xen.org/wiki/X86_Paravirtualised_Memory_Management#Introduction)  
[The Definitive Guide to Xen](https://play.google.com/books/reader?printsec=frontcover&output=reader&id=ePLQOOQA9ysC&pg=GBS.PT163)  

#PV MMU Model (Direct Paging)

##Overview
- `machine addresses` in Xen are the physical addresses in RAM
- `pseudo-physical addresses` are what a Guest thinks is RAM
- A `Physical to Machine (P2M)` mapping associates these

- Guest must be aware of P2M mapping
    - write entries mapping virtual addresses directly to the machine address space by mapping performing the mapping from pseudo physical to machine addresses itself using the P2M as it writes its page tables. This technique is known in Xen as direct paging.

##Page Types
1. None
2. LN: Page table at level N
3. Segment Descriptor: Used as part of global or local descriptor tables
4. Writable

- Types are only writable when typecount is 0
- LN Pages can only refer down one level of pages

##Updating Page Tables
- `HYPERVISOR_mmu_update`
    - Sets machine address to Page Table Entry
- `HYPERVISOR_update_va_mapping`
    - Maps virtual address to a page entry

**I think** we need to use `HYPERVISOR_mmu_update` to get a new page and then use `HYPERVISOR_update_va_mapping` to associate that page with a virtual address. Maybe try [something like this](https://github.com/mirage/mini-os/blob/8d84345a20d8a46ea26379c9f19961f6aa3e6e83/arch/x86/mm.c#L668) to create a bunch of pages and then work on a "proper" solution afterwards

#Mini-OS Memory Allocation
1. `arch_init_mm` @ [8d84345a](https://github.com/mirage/mini-os/blob/8d84345a20d8a46ea26379c9f19961f6aa3e6e83/arch/x86/mm.c#L887)
    - calls `build_pagetable`, which repeatedly calls `HYPERVISOR_mmu_update`
2. `map_shared_info` calls `HYPERVISOR_update_va_mapping` once for shared info struct

##Calls to `HYPERVISOR_update_va_mapping`

- **Called in `unmap_frames`, which we won't need.**
    - *`unmap_frames` is called in `munmap` and `tpm tis` which we won't need
    - arch/x86/mm.c:623:            call[i].op = __HYPERVISOR_update_va_mapping;
    - arch/x86/mm.c:637:            printk("update_va_mapping hypercall failed with rc=%d.\n", ret);
    - arch/x86/mm.c:645:                printk("update_va_mapping failed for with rc=%d.\n", ret);
- **Called in `alloc_contig_pages`, which looks useful but never gets called**
    - arch/x86/mm.c:725:        call[i].op = __HYPERVISOR_update_va_mapping;
    - arch/x86/mm.c:737:        printk("Odd, update_va_mapping hypercall failed with rc=%d.\n", ret);
    - arch/x86/mm.c:769:        call[i].op = __HYPERVISOR_update_va_mapping;
    - arch/x86/mm.c:782:        printk("update_va_mapping hypercall no. 2 failed with rc=%d.\n", ret);
- **Called in `clear_bootstrap` which gets called in `arch_init_mm`**
    - arch/x86/mm.c:807:    if ( (rc = HYPERVISOR_update_va_mapping(0, nullpte, UVMF_INVLPG)) )
