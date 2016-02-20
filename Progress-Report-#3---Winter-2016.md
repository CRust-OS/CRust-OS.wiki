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

Additionally, we began to assign our tasks for the coming milestones. Jit was assigned LWIP integration, and we added "serving a web page" as a target goal on demo day.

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

With memory management achieved, we began looking at the LwIP "Light-weight Internet Protocol" Library, which we will use to serve network requests. We worked on porting LwIP to Crust, following LwIP documentation and other ports of LwIP. This was similar to the work we did with porting `dlmalloc`. Currently, we have almost all of the functionality needed for a basic port of LwIP except a system clock driver.

Progress has been made on implementing grant tables, which are on the critical path for the next milestone. "Grant tables" are a mechanism for sharing data between guest domains and the hypervisor. They are required to implement networking and support for block devices, and as such are crucial for future development.

We've added support for XenStore, the mechanism by which the hypervisor advertises virtual devices to guest domains. This takes us closer to our goal of serving a web page from Crust.

#Future Plans
##LwIP port
We will refer to Mini-OS's port of LwIP and the The Definitive Guide's details on Networking and start copying code for networking. This will, however, be dependent on our work on grant tables and device discovery. We can see that Mini-OS has a source file `lwip-net.c` which is the connection between LwIP and mini-os's network driver. This will run on top of the virtualized networking interface from Xen to provide us with networking

##Finishing grant table support
Grant table support is necessary to support block devices and network devices. It's already well under way, and should be completed by the end of the coming iteration.

##System clock driver
Time support is necessary to support TCP/IP, and LwIP requires it. An example implementation is described in section 3.4 of *The Definitive Guide to the Xen Hypervisor*.

-------------------

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

- Scott worked on implementing grant table support.
- Jit finished up Memory Management and began porting LWIP
- Carl was debugging why gdb crashes Xen and implementing XenStore support