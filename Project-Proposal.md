Project title: Unikernel.rs

Group members:

| Full name             | Student ID# | E-mail address                      | Course   |
|-----------------------|-------------|-------------------------------------|----------|
| Carl Patenaude Poulin | 260482798   | carl.patenaudepoulin@mail.mcgill.ca | ECSE-456 |
| Scott Cooper          | 260503452   | scott.cooper2@mail.mcgill.ca        | ECSE-456 |
| Jit Kanetkar          | 260504913   | satyajit.kanetkar@mail.mcgill.ca    | ECSE-456 |

Project	supervisor(s): Associate Professor Muthucumaru Maheswaran (hereafter "[Professor] Mahesh"), McGill University, Department of Electrical and Computer Engineering.

Intellectual property: **To be discussed with Mahesh.** Tentative: MIT license/public domain.

Non-disclosure agreement: none required.

Group meetings and meetings with advisor(s): **To be discussed with Mahesh.** Tentative: scrum-style development, with 2-3 meetings per 2-week sprint.

Project requirements:

* Access to a Xen hypervisor. We can install it on our own computers; alternatively, we can ask the Trottier help desk to install it on the third floor machines.

* Meeting rooms. Those on the third and fifth floor of Trottier will do nicely.

* Workspaces for pair programming. Again, the third and fifth floor of Trottier have suitable installations.

Project abstract:

More than a mere buzzword, cloud computing is redefining the practice of software development. Fewer and fewer software companies and IT departments choose to maintain on-premises server hardware; server administrators instead opt to rent server infrastructure from cloud computing providers such as Amazon or Microsoft.

Much of the value of rented infrastructure derives from the idealized interface it offers to developers and administrators. On-premises systems require all sorts of gymnastics, from hardware diagnostics to in-place software updates, that systems administrators hope to avoid by hosting their infrastructure in the cloud. Unfortunately, current server operating systems were not designed for this model. Many of the features they bundle are at best useless in a cloud setting, and at worst expensive, slow and insecure.

Our proposed alternative is the design of a cloud-based operating system kernel, also known as a unikernel or library operating system. A unikernel consists of the bare minimum required to run an application as a virtual server in the cloud; it does away with almost all of the features traditionally associated with server operating systems, resulting in startup times, storage requirements and an attack surface potentially reduced by orders of magnitude.

We settled on the Rust programming language for the implementation of this kernel. Rust is a systems language with a security twist: through the use of a substructural type system, it catches at compile-time large classes of programmer errors such as null pointer dereferences and use-after-free bugs. We believe that this makes Rust the best choice for security-critical, high-performance software development.

We selected the Xen hypervisor as a cloud platform for our unikernel to run on; it has extensive documentation and industry adoption. In particular, it is the workhorse of the juggernaut Amazon Web Services.

At the end of this project, we expect to deliver a unikernel running on the Xen hypervisor capable of running a useful subset of Rust application code.