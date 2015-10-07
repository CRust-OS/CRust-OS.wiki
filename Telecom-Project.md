#Sending TCP Structured Data as a Byte Stream
##Problem 
For our Design Project, we are making a Unikernel Operating System. A Unikernel OS allows a webapp to be deployed on a cloud service provider as an operating system. This allows for increased Safety, due to a lower surface area, and Scalability, by enabling new instances to be run very quickly.  
As our project is further developed, we'll need to integrate it with the actual internet. Many standard network utilities (eg. telnet) rely on TCP, and this project will allow us to eventually use these utilities to test our Unikernel. By implementing the logic of TCP as a byte stream, we will be able to use the implementation, without making any assumptions about the structure of our Unikernal.

##Methodology
We are building our Operating System in Rust, an up and coming systems programming language, and will continue to use Rust for our Project. By focusing on the TCP section in our Textbook, we'll be able to actually implement our project. 

##Testing
Rust includes a good Unit Testing and Integration toolkit, which we'll throughout the development process. Finally, we'll demo our actual communication system by sending data across two terminals, on the same computer.

##Workload
As a three person group, the workload will be less than that of a 5-6 person group. Although we are fewer people, all groups members have experience with the Rust programming language, and two members have experience implementing protocols, although at a higher level. As such, implementing the encoding/decoding of byte streams, in addition to the TCP protocol is valid amount of work for a group of this size with the given level of experience.