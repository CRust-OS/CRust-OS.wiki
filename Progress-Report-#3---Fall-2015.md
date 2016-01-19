# CRust-OS
| Full name             | Student ID# | E-mail address                      |
|-----------------------|-------------|-------------------------------------|
| Carl Patenaude Poulin | 260482798   | carl.patenaudepoulin@mail.mcgill.ca |
| Scott Cooper          | 260503452   | scott.cooper2@mail.mcgill.ca        |
| Jit Kanetkar          | 260504913   | satyajit.kanetkar@mail.mcgill.ca    |

#Project supervisor(s)
Associate Professor Muthucumaru Maheswaran (maheswar@cs.mcgill.ca)  (hereafter "[Professor] Mahesh"), McGill University, Department of Electrical and Computer Engineering.

# Meetings
## Meetings With Professor
**Tue, Oct 13**  
This week, we discussed our progress, which included libcollections, the Rust Data Structures library working on Xen and starting to work on system calls and porting a libc. However, we are having a hard time with Xen and MiniOS and are considering changing our path. We will either scrap MiniOS and build directly on Xen, or continue our idea of a Library Operating System, but target ARM instead of Xen. Additionally, we are moving our meeting times to be on Tuesdays where our progress reports are not due.

**Tue, October 20**  
We continued discussing our future plans. Having explored more into Zinc, we concluded that we would run into many of the same issues we have with Xen. We have decided on building off Xen directly, using MiniOS as a reference implementation. Next, we will build off the hypercall ABI provided by MiniOS.  
We also set a goal to have a "Hello World" Unikernel running for this semester. 

## Group Meetings

**Tue, October 13**
Met to discuss our progress on getting newlib integrated with our toolchain, and discussed a possible change of strategy. More research is needed.

**Fri, October 16**  
Met to discuss the future of our project. We looked at [zinc.rs](www.github.com/hackndev/zinc), a bare metal stack made entirely in Rust and assembly. We will start by exploring Zinc, making sure it compiles properly and then start working on a bare metal OS.

**Tue, October 20**  
Having explored more into Zinc, we concluded that we would run into many of the same issues we have with Xen. However, we will be building directly off Xen instead of MiniOS. By using more of our own code, we will skip the tediousness of integrating with other systems. Also, we plan to start pair programming, with three sessions between all of us.

**Sat, October 24**  
We met briefly in order to discuss issues we had started to encounter. We are currently trying to get Xen to boot an [ELF file](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format).

#Project Readings
##Unikernels
[Why unikernels might kill containers in five years](http://viethip.com/2015/10/10/why-unikernels-might-kill-containers-in-five-years/)
[Unikernels: Rise of the Virtual Library Operating System] (https://queue.acm.org/detail.cfm?id=2566628)
[After Docker:
Unikernels and Immutable Infrastructure](https://medium.com/@darrenrush/after-docker-unikernels-and-immutable-infrastructure-93d5a91c849e)
[Unikernels For Everyone](http://amirchaudhry.com/unikernels-for-everyone/)
[Deploying real-world software today as unikernels on Xen](http://events.linuxfoundation.org/sites/events/files/slides/xdps15-talk-final_0.pdf)
[Various Xen/ELF Documentation](https://github.com/CRust-OS/CRust-OS/wiki/Xen-ELF-header)
##To Read
[A minimal x86 kernel](http://blog.phil-opp.com/rust-os/multiboot-kernel.html)
[Xen Blog](https://blog.xenproject.org/tag/unikernels/)

##Xen
[Mini-OS-DevNotes](http://wiki.xenproject.org/wiki/Mini-OS-DevNotes)  
[How to run Redis natively on Xen](http://bleikertz.com/blog/redis-native-xen.html)  
[Xen 3.3 Feature: Stub Domains](https://blog.xenproject.org/2008/08/28/xen-33-feature-stub-domains/)  
[Stub Domains: A Step Towards Dom0 Disaggregation (slides)](http://www-archive.xenproject.org/files/xensummitboston08/SamThibault_XenSummit.pdf)  

##Toolchain
[GCC Cross-Compiler](http://wiki.osdev.org/GCC_Cross-Compiler)  
[Porting newlib](http://wiki.osdev.org/Porting_Newlib)  
[The Red Hat newlib C Library](https://sourceware.org/newlib/libc.html)

#Recent Progress  
We decided to work off Xen's ABI opposed to Zinc or Mini-OS. Our big issue this week was making an ELF that Xen could accept. This involved doing a lot of research ([seen on our wiki](https://github.com/CRust-OS/CRust-OS/wiki/Xen-ELF-header)) about how Xen interacts with ELF. We ended up basing our design off a [Xen testing framwork](http://xenbits.xen.org/gitweb/?p=people/andrewcoop/xen-test-framework.git). Once we fixed our ELF and loader scripts, we managed to run our own x86 assembly, even making a hypercall. However, as we tried to print to console, we ran into issues which we haven't resolved yet.

Over the past two weeks, we've went from being unsure about the future of our project to running our code on Xen.

#Future Plans
We have set a goal to have a "Hello World" kernel by the end of the semester. This would entail calling our assembly code to load the Crust kernel and then print "Hello World" to the console. This "Hello World" will be printed in either Rust or Assembly, depending on our status, and will demonstrate our ability to make hypercalls. Hopefully, we can implement a set of system calls (like `sbrk()`) and be able to start writing our Operating System.

While we were very hopeful in the beginning of the semester, our expectations decreased with time. At the last progress report we hoped to have a "hello world" kernel at the end of this semester, and we are on our way to reaching that goal.

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

#Appendix

- `Hypercalls` The equivalent of Syscalls, but they interface with the Xen hypervisor instead of an OS Kernel.

- `sbrk()` The "set break" system call. It increases the heap size. 

- `ELF` Executable and Linkable Format