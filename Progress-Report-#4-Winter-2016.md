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
We scheduled a meeting with Professor Mahes for Tuesday, March 8th 2016 but it was canceled. We will be meeting with him next week.

## Group Meetings
**Friday, March 11th**
We met to discuss what we had done over break and our plans for the presentation. It looks like we won't be able to complete TCP/IP, so we are focusing on making a console calculator application.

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

TODO Carl
- shared info page
- bug fixes

Some work was also done on supporting networking. We began porting some Xen specific networking constructs from Mini-OS and The Definitive Guide. However, all this functionality is reliant on grant tables, and likely won't be used during our demonstration.

#Future Plans

Because we will not have networking by the demo date, we are focusing our efforts on having a demo that includes some visual component. We have decided to write a small math interpreter that will run on our library. To this end, there are two tasks we need to accomplish:
1) Writing the interpreter itself
2) Enabling the user to input data via the console

-------------------

#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

- Scott worked on implementing grant table support.
- Jit finished up Memory Management and began porting LWIP
- Carl was debugging why gdb crashes Xen and implementing XenStore support