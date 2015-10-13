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
**Tue, September 29**<br>
In this meeting with Professor Mahesh, we discussed the current state of the project; that we had Rust libcore running, however we were unable to run any other libraries. In addition, Professor Mahesh was able to allow us access to a lab machine running Xen.

## Group Meetings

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

#Recent Progress
As of this report, we have successfully been able to use libcollections and liballoc in MiniOS. These libraries include facilities for general purpose data structures such as vectors, in addition to heap allocation. Due to continuing difficulties involving the system calls Rust requires and the ability for MiniOS to provide them, progress has not been as fast as we had hoped.

#Future Plans
This weeks plans involve a larger scale reworking of MiniOS and Rust. Due to the limitations of the system calls provided by MiniOS, we will be taking a four pronged approach to resolving this. We have decided to use newlib, a minimal libc implementation that has a much lower system call requirement than glibc or musl. This will allow us to more quickly implement whatever functionality MiniOS does not already provide. In addition, we will be writing a cross compiler, to allow us to more quickly compile newlib with MiniOS. This is necessary due to the complexity of both the compiler flags required to run MiniOS on Xen, as well newlib being notoriously difficult to compile correctly. Finally, we will be patching the Rust compiler to allow us to target newlib as the libc implementation.

#Group Work Report
**Scott Cooper**: 3 Credits<br>
**Jit Kanetkar**: 3 Credits<br>
**Carl Patenaude Poulin**: 3 Credits<br>

Jit, Carl, and Scott have all spent a significant amount of time attacking the various problems we have from various sides. In addition, a large portion of the time spent over the past two weeks has involved peer programming, which allows for faster knowledge exchange. All three have been working to increase the number of libraries we will be able to support.
