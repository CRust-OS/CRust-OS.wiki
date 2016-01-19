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

#Recent Progress

#Future Plans


#Group Work Report
**Scott Cooper**: 3 Credits  
**Jit Kanetkar**: 3 Credits  
**Carl Patenaude Poulin**: 3 Credits  

Scott spent time working on initializing grant tables, and using the ring buffer for console IO, which included implementing memory barrier functions for consistency between the hypervisor and our OS. Carl worked on reorganizing the structure of our project, and initializing and using event channels. Jit began work on memory management, which is fundamental for integrating liballoc and libcollections, two critical Rust libraries. 
