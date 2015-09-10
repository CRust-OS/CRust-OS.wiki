For our decision to make a Unikernel Operating System in Rust, please see our [Project Abstract](Project-Proposal#project-abstract).

#Hypervisor

There are two hardware level Hypervisors which are designed for use with web oriented Library Operating systems, [Xen](http://xenproject.org/) and [KVM](http://www.linux-kvm.org/page/Main_Page). [QEMU](http://qemu.org/), a hosted hypervisor which can run at near-native speeds on top of KVM, was another option.

We are using the Xen Hypervisor because others require OS level support for their features. Documentation on the actual OS level support needed was lacking. Xen, however, distributes an OS Kernel called [Mini-OS](http://wiki.xen.org/wiki/Mini-OS) which takes care of the booting process for Xen, and then can be built on to create our own CRust-OS. 


