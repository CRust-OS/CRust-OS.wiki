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
**Fri, September 4**<br>
Meeting with Prof. Mahesh to discuss the plan for the project. This included possible alternatives to the original proposal, in addition to future plans.

## Group Meetings
**Wed, September 9**<br>
Group meeting to discuss project name, and establish more concrete details for the proposal. 

**Wed, September 16**<br>
Group meeting to discuss whether a Xen server is necessary for the project, as well as the structure of the Github repository code will be hosted on. 

**Fri, September 19**<br>
Discussion about issues encountered so far while configuring Xen on personal machines, and ideas about how to solve these issues. For those with Xen configured, discussion of running Mini-OS, and integrating Rust without the shared library into Mini-OS.

**Wed, September 23**<br>
Meeting to continue discussing the integration of Rust without libstd into Mini-OS, including linking static `libm` and `libc` into Mini-OS. Discussion of ideas to overcome obstacles with Rust's standard library  requiring a shared library, while Xen requires a completely static executable.

**Fri, September 25**<br>
Continued discussion about integration of Rust's standard library into Mini-OS, and possible ways to create a fully static executable with Rusts standard library. Discussion about issues with Mini-OS' custom linker script.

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
As of the writing of this report, we have successfully run Rust code on Mini-OS. The sample program we used performs addition, heap allocation, and utilizes various features of Rust's libcore. We have not been able to run Rust's standard library libstd, due to issues with linking native libraries into Mini-OS. This issue is being approached from multiple angles. Libstd is comprised of various, smaller libraries, and as such, we are working to individually include each of these libraries, in an effort to determine which of the libraries is causing the issue. In addition, we are attempting to use an alternative libc `musl`, to determine if the issue is the GNU libc, glibc.

We are planning to look at two major projects, MirageOS and Rump. Both of these projects used Mini-OS, and likely ran into similar issues to us. Additionally, we are planning to start using Peer Programming.

#Future Plans
Our main focus for the next few weeks is on getting libstd to work properly with Xen. We will be taking a two pronged approach to this, with Scott and Carl trying to get the full libstd to work while Jit will try getting libcollections, a data structure library, to work. We will be trying to use Newlib instead of glibc as our C standard library. Newlib is supported by Mini-OS and will hopefully ease the processes of getting the Rust standard library working. Additionally, Carl will continue talking with McGill IT to get an Ubuntu server with Xen, in order to have a stable testing environment. 

If we are unable to use more libraries after the next 2 weeks, we will start to develop our OS without standard library support. While this will hinder the actual useability, it will allow us to start development, and would be reusable if we manage to get libstd working at a later date. 

#Group Work Report
**Scott Cooper**: 3 Credits<br>
**Jit Kanetkar**: 3 Credits<br>
**Carl Patenaude Poulin**: 3 Credits<br>

Both Jit and Scott spent approximately the same amount of time working to get libcore and libstd running on Mini-OS via alternative ways. Carl took care of documentation and spent that time setting up Xen on his machine.
