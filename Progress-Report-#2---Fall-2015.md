# CRust-OS
| Full name             | Student ID# | E-mail address                      |
|-----------------------|-------------|-------------------------------------|
| Carl Patenaude Poulin | 260482798   | carl.patenaudepoulin@mail.mcgill.ca |
| Scott Cooper          | 260503452   | scott.cooper2@mail.mcgill.ca        |
| Jit Kanetkar          | 260504913   | satyajit.kanetkar@mail.mcgill.ca    |

#Project supervisor(s)
Associate Professor Muthucumaru Maheswaran (hereafter "[Professor] Mahesh"), McGill University, Department of Electrical and Computer Engineering.

# Meetings
## Meetings With Professor
**Tue, September 29**  
In this meeting with Professor Mahesh, we discussed the current state of the project; that we had Rust libcore running, however we were unable to run any other libraries. In addition, Professor Mahesh was able to allow us access to a lab machine running Xen.

## Group Meetings
**Mon, September 28**  
Met to discuss the Rumprun system, a competing system that just came out. We discussed using Rumprun as a foundation for our work, and decided against.

**Tue, September 29**  
Met to discuss our options in terms of picking a `libc` implementation - newlib, glibc, musl and rolling our own were the main options. We settled on glibc, with newlib as a backup.

**Mon, October 5**  
Discussed how we could make our semester project in ECSE 414 (Introduction to Telecommunications) tie into this project, and in particular how to plan our Telecom project to be able to reuse our work.

**Mon, October 6**  
Met to work on getting additional Rust library code to compile, specifically `libcollections`. Excluded glibc as an option, and worked on getting newlib integrated with our toolchain.

**Tue, October 13**  
Met to discuss our progress on getting newlib integrated with our toolchain, and discussed a possible change of strategy. More research is needed.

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
As of this report, we have successfully been able to use libcollections and liballoc in MiniOS. These libraries include facilities for general purpose data structures such as vectors, in addition to heap allocation. Due to continuing difficulties involving providing Rust the libc implementation it requires, progress has not been as fast as we had hoped.

#Future Plans
We find ourselves at a crossroads. Our initial strategy was to package Mini-OS with a libc implementation; this would have allowed us to develop our kernel with the full power of the Rust standard library. This is proving to be a much more effort-intensive task than we expected. As a result, we will be reassessing our strategy and our goals. The alternatives we are considering are:

* Reducing the scope of our project, and starting from a smaller set of existing software libraries. In this scenario, we do not use an existing libc implementation; instead, we implement required system calls and functions as we need them. The resulting unikernel would NOT be able to run the vast majority of Rust code; rather, it would only be able to run code which uses a restricted subset of the Rust standard library.

* We could move our target platform away from Xen and onto a microcontroller. This would solve many of our toolchain woes, as toolchains for many embedded systems already exist for Rust.

* We could build on an existing Rust operating system, for example Redox. We could then piggyback on their toolchain, and learn from their experience.

The next work period will involve evaluating our various options, and starting discovery work on the one we settle on.

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

All three of us have all spent a significant amount of time attacking our toolchain problems. We tried several approaches, in parallel and together. In addition, a large portion of the time spent over the past two weeks has involved peer programming, which allows for faster knowledge exchange. All three have been working to increase the number of libraries we will be able to support.