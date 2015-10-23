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
**Tue, September 29**  
In this meeting with Professor Mahesh, we discussed the current state of the project; that we had Rust libcore running, however we were unable to run any other libraries. In addition, Professor Mahesh was able to allow us access to a lab machine running Xen.

**Tue, Oct 13**  
This week, we discussed our progress, which included libcollections, the Rust Data Structures library working on Xen and starting to work on system calls and porting a libc. However, we are having a hard time with Xen and MiniOS and are considering changing our path. We will either scrap MiniOS and build directly on Xen, or continue our idea of a Library Operating System, but target ARM instead of Xen. Additionally, we are moving our meeting times to be on Tuesdays where our progress reports are not due.

**Tue, October 20**  
We continued discussing our future plans. Having explored more into Zinc, we concluded that we would run into many of the same issues we have with Xen. We have decided on building off Xen directly, using MiniOS as a reference implementation. With this, we will build off the hypercall ABI provided by MiniOS.  
We have set a goal of having a "Hello World" Unikernel running for this semester. 

## Group Meetings
**Mon, September 28**  
Met to discuss the Rumprun system, a competing system that just came out. We discussed using Rumprun as a foundation for our work, and decided against.

**Tue, September 29**  
Met to discuss our options in terms of picking a `libc` implementation - newlib, glibc, musl and rolling our own were the main options. We settled on glibc, with newlib as a backup.

**Mon, October 5**  
Discussed how we could make our semester project in ECSE 414 (Introduction to Telecommunications) tie into this project, and in particular how to plan our Telecom project to be able to reuse our work.

**Mon, October 6**  
Met to work on getting additional Rust library code to compile, specifically `libcollections`. Excluded glibc as an option, and worked on getting newlib integrated with our toolchain.


**Fri, October 16**  
Met to discuss the future of our project. We looked at [zinc.rs](www.github.com/hackndev/zinc), a bare metal stack made entirely in Rust and assembly. We will start by exploring Zinc, making sure it compiles properly and then start working on a bare metal OS.

**Tue, October 20**  
Having explored more into Zinc, we concluded that we would run into many of the same issues we have with Xen. However, we will be building directly off Xen instead of MiniOS. By using more of our own code, we will skip the tediousness of integrating with other systems. Also, we plan to start pair programming, with three sessions between all of us.

#Project Readings
##Unikernels
[Why unikernels might kill containers in five years](http://viethip.com/2015/10/10/why-unikernels-might-kill-containers-in-five-years/)
[Unikernels: Rise of the Virtual Library Operating System] (https://queue.acm.org/detail.cfm?id=2566628)
[After Docker:
Unikernels and Immutable Infrastructure](https://medium.com/@darrenrush/after-docker-unikernels-and-immutable-infrastructure-93d5a91c849e)
[Unikernels For Everyone](http://amirchaudhry.com/unikernels-for-everyone/)

##To Read
[Xen Blog](https://blog.xenproject.org/tag/unikernels/)
[Deploying real-world software today as unikernels on Xen](http://events.linuxfoundation.org/sites/events/files/slides/xdps15-talk-final_0.pdf)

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
We decided to base off Xen's ABI. We started programming in group sessions and...

#Future Plans


#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

