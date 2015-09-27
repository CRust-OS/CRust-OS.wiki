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