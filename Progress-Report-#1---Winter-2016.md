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
As of January 19th, 2016, our group has not met with Professor Maheswaran, although a meeting is planned for next week.

## Group Meetings
### January 8th, 2016
During this meeting, our group established the goals for this semester and their priorities. The highest priority items are console IO, memory management, and network. Although concurrency is one of our goals, it is a time consuming task that is not critical for what we would like to demo at the end of the semester. 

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
Recently, we got basic memory management working. While our ultimate goal involves a proper "Buddy" allocator,
we currently have a basic "Watermark" allocator, which can't free memory. This system just keeps track of the
last allocated slot of memory, and allocates memory at that address while needed. Even with it's limitations,
this system allowed us to port Rust's `alloc` library, which can allows for types such as `Box` to be used.

#Future Plans
##Clean Up
We plan to reorganize our code base in order to make it to be more friendly for later development. This process
is well on it's way and can be seen in the `reorg` branch. Additionally, we want to use standard Rust tooling
(ie. Cargo) in order to compile CRust.

##Ring Buffer
A standard in Xen and lock-free, concurrent programming is a ring buffer. This allows for a read/write queue
to allow for communication between Xen and CRust. It is critical that we allow our implementation to work 
properly, in order to ease head aches in the future. We expect the Mini-OS implementation for networking uses
such a ring buffer, and will try to base our design off it. However, in order to increase code reuse we will
try to implement our ring buffer in a generic way.

Part of this involves resolving issue #31. We need to set up Grant Tables in order to properly access devices
via Xen. We think this works, as is demonstrated by console output (9aa599380055115180ef5616f9a28ce9adca1197),
but we need to ensure this works in other cases

##Device Discovery
A core feature of a Unikernel Operating System is networking. From our research, we need Device Discovery in
order for our CRust to start using the network interface provided by Xen. This is reliant on being able to
actually communicate with the device, which requires a Ring Buffer

##Allocation
As mentioned above, we ultimately want to use a "Buddy" allocator. We will use the `jemalloc` implementation
and it's paper as a reference for implementation. The buddy allocator is standard in Unix-based OS, and can be
seen be seen in `jemalloc` in FreeBSD and Linux. The Buddy System allows for quick partitioning and coalescing,
making it ideal for our needs.

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

Scott spent time working on initializing grant tables, and using the ring buffer for console IO, which included implementing memory barrier functions for consistency between the hypervisor and our OS. Carl worked on reorganizing the structure of our project, and initializing and using event channels. Jit began work on memory management, which is fundamental for integrating liballoc and libcollections, two critical Rust libraries. 
