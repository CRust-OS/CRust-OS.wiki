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
We met with Professor Mahesh on Tuesday, February 29th. The primary focus of our discussion was the best means by which to handle that Xen does not provide our kernel a contiguous memory space, as we had previously thought. As a result of this meeting, and our discussion within our group, we came to the conclusion that we would need to implement paging for our kernel. We decided that we would simply acquire a lot of pages at boot time, and simply use them as needed, avoiding the complications of real paging.

## Group Meetings
**9/2/2016**
In this meeting, we tried to reason why memory management wasn't working. We began to look at our linker script and noticed that we never explicitly allocated space for the heap, which ended up fixing our problem. Additionally, we noticed that our stack was upside, which we as an issue.

Additionally, we began to reassign our tasks. Jit was assigned LWIP integration, and we added "serving a web page" as a target goal on demo day.

**19/2/2016**
This was a short meeting where we discussed what was worked on over the past week. It is entirely covered by the Recent Progress section.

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
This week, we managed to finish our port of `dlmalloc` to CRust. Our previous issue with page faults was fixed by specifically allocating space for the heap in `crust.lds`. Ultimately, we did not follow our plan from our meeting with Professor Mahes, as the explicit allocation of heap space sufficed. We were also able to allocate a large array on the heap and could verify that it was preserving data. With this, we can say that we are allocating memory well.

With Memory Management, we began looking the LWIP "Light Weight Internet Protocol" Library, which we will use to serve network requests. We worked on porting LWIP to Xen, following LWIP documentation and other ports of LWIP. This was similar to our work with `dlmalloc`, as we want to reach symbol parity between LWIP and CRust. Currently, we have almost all of the functionality needed for LWIP, but we need add a `sys_now` function to get the system time in milliseconds.

Progress has been made on implementing grant tables. Although grant tables are not on the critical path at the moment, they are required to implement networking and block IO, and as such are crucial for future development.

#Future Plans
##Networking
We will refer to Mini-OS's port of LWIP and the The Definitive Guide's details on Networking and start copying code for networking. This will, however, be dependent on our work on grant tables and device discovery. We can see that Mini-OS has a source file `lwip-net.c` which is the connection between LWIP and mini-os's network driver. This will run on top of the virtualized networking interface from Xen to provide us with networking

-------------------
**Old Stuff**
#Recent Progress
More progress has been made on memory management. We successfully ported `dlmalloc` to CRust and are able to use `alloc::Box` to both allocate and free memory. However, we encounter page faults after too much memory has been allocated. We think that handling page faults via Xen's API is all that is needed, but more research needs to be done on this matter.

In addition, progress has been made on extending the functionality of the console, making it accessable via a `Writable` object which in turn allows us to use the rust `write!` and `writeln!` macros which provides build-int support for format strings. 

We have also implemented of a set of generic RingBuffer trait, which allows for abstraction over the specific aspect of Xen that requires the ring buffer. This allows us to both reduce the code base, and increase the ease with which new features can be added to our project. 

#Future Plans
##Grant Table
More work is required on Grant Tables to fully provide the requisite interface. As stated previously, Grant Tables are needed for network and block IO, and this interface must be completed before networking can begin.

##Lock-free ring buffer
Xen requires inter-domain communication to be performed via a user-provided lock-free ring buffer. We do not believe the reference implementation in Mini-OS to be thread-safe; we might need to provide our own using a different reference.

##Device discovery
A core feature of a Unikernel Operating System is networking. From our research, we need Device Discovery in order for our CRust to start using the network interface provided by Xen. This is reliant on being able to actually communicate with the device, which requires a lock-free ring buffer data structure - not at all a simple proposition.

##Panic support
Much existing Rust code uses "panics", Rust's equivalent to C++ exceptions. We will need to implement support for system primitives such as `_Unwind_Resume` in order to support panics. However, we are pushing this back after reading [Set Up Rust (for OS development)](http://os.phil-opp.com/set-up-rust.html), which indicates that panics aren't as urgent as we thought. Setting the `-Z no-landing-pads` flag allows us to compile, though with limited data after a panic.

-------------------

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

- Scott worked on implementing grant table support.
- Jit finished up Memory Management and began porting LWIP
- Carl was debugging why gdb crashes Xen and working on device discovery