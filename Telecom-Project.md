#Encoding and decoding TCP packets

Satyajit Kanetkar
Carl Patenaude Poulin
Scott Cooper

The TCP/IP network stack is the backbone of modern networking. Thanks to features like error-correction and reliable, in-order packet delivery, it abstracts over unreliable networks to provide a seamless byte stream interface.

##Problem statement

Over the next semester, we will implement a high-performance library for encoding and decoding TCP packets. We will use formal methods to show that our implementation is free of certain classes of bugs common in unmanaged software, such as data races and resource leaks.

Our goal is to include this in our engineering senior project, a library operating system kernel.

##Methodology

We will use the TCP section of the class textbook as a reference. Our implementation will revolve around parser combinators, a language for creating encoders and decoders for structured data.

##Testing

We are going to implement our TCP library in Rust, a systems programming language notorious for its substructural type system. Substructural types are a language which programmers can use to encode program invariants on resource usage. We will use unit tests to thoroughly verify that our implementation produces results concordant with existing systems.

##Workload breakdown

All three members will work on implementation. Carl and Scott will work on formally verifying program invariants; Scott and Jit will design unit tests for maximum coverage; and Carl and Jit will use benchmarking to produce performance statistics.