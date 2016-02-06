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
We have not met with Professor Mahesh since our midpoint presentation last semester. This is because of various schedule conflicts with Professor Mahesh's schedule, and a lack of urgent need to meet, however a meeting is planned for February 9th.

## Group Meetings
### Thursday February 4th
We discussed how we were going to implement our ring buffer, particularly on the use of a streaming iterator. In the end, we concluded more research needed to be done on this matter. Additionally, we showed code changes
to each other, allowing for a knowledge transfer.

#Project Readings
##Unikernels
[Unikernels: Rise of the Virtual Library Operating System](https://queue.acm.org/detail.cfm?id=2566628)
[After Docker: Unikernels and Immutable Infrastructure](https://medium.com/@darrenrush/after-docker-unikernels-and-immutable-infrastructure-93d5a91c849e)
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
[dlmalloc Allocator](http://gee.cs.oswego.edu/dl/html/malloc.html)

#Recent Progress
More progress has been made on memory management. We successfully ported `dlmalloc` to CRust and are able to use `alloc::Box` to both allocate and free memory. However, we encounter page faults after too much memory has been allocated. We think that handling page faults via Xen's API is all that is needed, but more research needs to be done on this matter.

In addition, progress has been made on extending the functionality of the console, making it accessable via a `Writable` object which in turn allows us to use the rust `write!` and `writeln!` macros which provides build-int support for format strings. 

We have also implemented of a set of generic RingBuffer trait, which allows for abstraction over the specific aspect of Xen that requires the ring buffer. This allows us to both reduce the code base, and increase the ease with which new features can be added to our project. 

#Future Plans
##Grant Table
Xen requires Grant Tables for inter-domain communication, including between DomU and Dom0. Grant tables serve as the basis for Block and Network IO, therefore a working Grant Table interface is required. 

##Lock-free ring buffer
Xen requires inter-domain communication to be performed via a user-provided lock-free ring buffer. We do not believe the reference implementation in Mini-OS to be thread-safe; we might need to provide our own using a different reference.

##Device discovery
A core feature of a Unikernel Operating System is networking. From our research, we need Device Discovery in order for our CRust to start using the network interface provided by Xen. This is reliant on being able to actually communicate with the device, which requires a lock-free ring buffer data structure - not at all a simple proposition.

##Heap allocation
As of last week, we had planned to base our malloc implementation off of `jemalloc`. However, as we started the working, we found that `dlmalloc` would be significantly easier to work with, opposed to a custom implementation. `dlmalloc` allows for customization by modifying compiler flags, making it simple to port to CRust. We have dmalloc working in the basic sense, but page faults after too much memory is allocated. We are currently working to handle page faults in Xen.

##Panic support
Much existing Rust code uses "panics", Rust's equivalent to C++ exceptions. We will need to implement support for system primitives such as `_Unwind_Resume` in order to support panics. However, we are pushing this back after reading [Set Up Rust (for OS development)](http://os.phil-opp.com/set-up-rust.html), which indicates that panics aren't as urgent as we thought. Setting the `-Z no-landing-pads` flag allows us to compile, though with limited data after a panic.

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

- Scott worked on implementing the generic RingBuffer and providing improved support for console IO
- Jit worked on porting `dlmalloc` to CRust to allow for heap allocation