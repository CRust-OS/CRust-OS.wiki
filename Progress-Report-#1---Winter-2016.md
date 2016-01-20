# CRust-OS
| Full name             | Student ID# | E-mail address                      |
|-----------------------|-------------|-------------------------------------|
| Carl Patenaude Poulin | 260482798   | carl.patenaudepoulin@mail.mcgill.ca |
| Scott Cooper          | 260503452   | scott.cooper2@mail.mcgill.ca        |
| Jit Kanetkar          | 260504913   | satyajit.kanetkar@mail.mcgill.ca    |

#Project supervisor(s)
Associate Professor Muthucumaru Maheswaran (hereafter "[Professor] Mahesh"), McGill University, Department of Electrical and Computer Engineering.

# Meetings
## Meetings With Advisor
We have not met with Professor Mahesh since our midpoint presentation last semester. Our first meeting of the semester is scheduled for January 26th.

## Group Meetings
### January 8th, 2016
During this meeting, we established our goals for the coming semester.

* In order to demonstrate non-trivial functionality come demo day, our key priority for this semester is support for network programming.
* In order to facilitate this, we also plan on implementing console and memory management support. 
* Although supporting concurrency and persistent storage is one of our goals, those are time-consuming tasks which are not critical for what we would like to demonstrate on April 13. We will implement them if we have time.

### January 19th, 2016
We discussed our progress and future plans.

* We settled on spending some of our time for the next milestone reorganizing our code in order to facilitate further development.
* We discussed strategies for implementing a lock-free ring buffer data structure in order to communicate with the Xen hypervisor.
* More generally, we've settled on our goals for the next milestone (progress report).

#Project Readings
##Unikernels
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

###Allocation
[jemalloc Allocator](http://people.freebsd.org/~jasone/jemalloc/bsdcan2006/jemalloc.pdf)
[Buddy Allocator Optimizations](http://www.cs.au.dk/~gerth/papers/alcomft-tr-03-3.pdf)

#Recent Progress
Recently, we have basic memory management working. While our ultimate goal involves a proper "Buddy" allocator, we currently have a basic "Watermark" allocator, which can't free memory. This system just keeps track of the
last allocated slot of memory, and allocates memory at that address while needed. Even with it's limitations, this system enables us to port Rust's `alloc` library, which can allows for types such as `Box` to be used. (There is also one missing piece for `alloc` support: supporting panics, Rust's equivalent to C++ exceptions.)

We also have console support - both from the "emergency console", which is only accessable from a debug build of Xen, and from the normal guest console. Although this does not include input, this provides the ability to more easily debug our kernel, and to display critical information to the user at runtime. 

We've managed to use Cargo, Rust's official build system, to build our operating system binary. This paves the way to porting existing Rust code to Crust using a simple compiler flag.

#Future Plans
##Clean up
We plan to reorganize our code base in order to make it to be more friendly for later development.

##Lock-free ring buffer
Xen requires inter-domain communication to be performed via a user-provided lock-free ring buffer. We do not believe the reference implementation in Mini-OS to be thread-safe; we might need to provide our own using a different reference.

##Device discovery
A core feature of a Unikernel Operating System is networking. From our research, we need Device Discovery in order for our CRust to start using the network interface provided by Xen. This is reliant on being able to actually communicate with the device, which requires a lock-free ring buffer data structure - not at all a simple proposition.

##Heap allocation
As mentioned above, we ultimately want to use a "Buddy" allocator. We will use the `jemalloc` implementation and it's paper as a reference for implementation. The buddy allocator is standard in Unix-based OS, and can be seen be seen in `jemalloc` in FreeBSD and Linux. The Buddy System allows for quick partitioning and coalescing, making it ideal for our needs.

##Panic support
Much existing Rust code uses "panics", Rust's equivalent to C++ exceptions. In particular, heap allocation is done via an interface which requires panic support (in cases when the operating system runs out of memory). We will need to implement support for system primitives such as `_Unwind_Resume` in order to support panics, and thus heap allocation.

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

* Scott spent time working on initializing grant tables, and using the ring buffer for console IO, which included implementing memory barrier functions for consistency between the hypervisor and our OS.
* Carl ported Crust to the Cargo build system. He also added support for the emergency console and event channels. He worked on reorganizing the code to facilitate further development.
* Jit began work on memory management, which is fundamental for integrating liballoc and libcollections, two critical Rust libraries. 