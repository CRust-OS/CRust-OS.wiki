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
**TODO**

#Recent Progress
As of the writing of this report, we have successfully run Rust code on Mini-OS. The sample program we used performs addition, heap allocation, and utilizes various features of Rust's libcore. We have not been able to run Rust's standard library libstd, due to issues with linking native libraries into Mini-OS. This issue is being approached from multiple angles. Libstd is comprised of various, smaller libraries, and as such, we are working to individually include each of these libraries, in an effort to determine which of the libraries is causing the issue. In addition, we are attempting to use an alternative libc `musl`, to determine if the issue is the GNU libc, glibc.

**TODO** Read over, add stuff

#Future Plans
**TODO**

#Group Work Report
|       Team Member     | Course Load (Credits) | Percentage of Work |
|-----------------------|-----------------------|--------------------|
| Carl Patenaude Poulin |                       |                    |
| Scott Cooper          | 15                    |                    |
| Jit Kanetkar          |                       |                    |