The schedule will be dynamic and frequently updated here, as common for these kinds of informal meetings. We start with a round of self-introductions. From experience, self-introductions are a good scheduling tool, if kept short and to the point.

We would like therefore to ask everyone to prepare a 5-7 minute self-introduction, with 1-5 slides beside the title slide. It will be interesting to see on these slides a brief summary of one or two examples of your work related to the topic of the seminar. How have you used programming languages for data-intensive applications and how satisfactory was the result and the overall experience?  It is particularly interesting to hear of the areas where your techniques could be useful but are not used for some reasons, or new problem domains you are interested in exploring. If you have challenges in mind, please do collect and mention them.

Please also record here the title and abstract of an optional 20-30--minute talk, expanding on your self-introduction, especially the part about challenges, wishes, and unsolved problems.  Since the seminar is meant to be discussion-oriented, most of the talks will be scheduled dynamically as the discussion progresses. The time for the talk (10-40 minutes) will be determined at scheduling time. Your flexibility is greatly appreciated.

## First Day

*(See [Day #1 Daily Notes](Daily-Notes#day-1-1st-july-2019))*

On the first day, we will statically schedule a few things to kick off the meeting, meant to give the overview of a field and introduce the terminology, to make sure we are all on the same page.  We are also planning a round of 5 minute 1:1 chats with all the attendees so we all get a chance to have a quick conversation at the beginning.  We'll plan to start at 9AM each day.

Since the overall topic is on bridging different layers of the software stack, we would like some **tutorials** on each of these different layers, e.g., language, systems, and databases/storage.  If you would like to give one during the week, then add an entry in the [tutorials section](#Tutorials).

Given the small size of the meeting, we aim to structure the days to have talks and tutorials in the morning with breakout discussions and summaries in the afternoon. We will allocate a portion of the morning of the first day to brainstorm collectively about what some of these topics might be and add them here.

## Day 2-

- See [Daily Notes Day 2](Daily-Notes#day-2-2nd-july-2019)

## Day 3-

- Half day due to excursion.
- See [Daily Notes Day 3](Daily-Notes#day-3-2nd-july-2019)

## Tutorials

- Anil Madhavapeddy: Unikernels and MirageOS
- Suresh Jagannathan: Data-Driven Verification

## Talks

### Anil Madhavapeddy

*Title:* Osmose: An Architecture for Interspatial Communication

*Abstract:* Osmose is a new operating system designed to run on trillions of distributed devices, with a high degree of safety across the software stack and communications protocols between devices.  It raises a number of challenges about how to program disconnected, distributed devices with lots of data pooled around the world in enclaves rather than being centrally collated. I will discuss the overall architecture and motivation behind Osmose, describe the unikernel-based software stack, and raise some challenges around the communications methods.

### KC Sivaramakrishnan

*Title:* Merging across planets: Replicated Data Types on IPFS

*Abstract:* Mergeable Replicated Data Types (MRDTs) are a programming paradigm for distributed data stores that uses 3-way merge a la Git in order to resolve conflicting updates across replicas. Unlike CRDTs, MRDTs allow the developer to quickly implement new replicated data types by composing other MRDTs. MRDTs are also amenable to automated verification since the interesting merge semantics are captured in the *sequential* 3-way merge function. However, the 3-way merge imposes significant demands on the storage layer which needs to keep track of the causal history of the operations and efficiently store previous versions of the data structures. For this purpose, we utilize Irmin, a pure OCaml implementation of Git. We notice that Git remote protocol for synchronization across multiple nodes is not really suitable for MRDTs which generates a very large number of small objects. In this talk, I'll discuss some early work on using [Interplanetary File System (IPFS)](https://ipfs.io/), a peer-to-peer hypermedia protocol as a network layer for MRDTs on Irmin. If time permits, I will discuss [IPLD](https://ipld.io/), a unified data model for the web, and how it might make the problem of solving distributed garbage collection for MRDTs easier. 

### KC Sivaramakrishnan

*Title:* Relational Reasoning for Mergeable Replicated Data Types

*Abstract:* Programming geo-replicated distributed systems is challenging given the complexity of reasoning about different evolving states on different replicas. Existing approaches to this problem impose a significant burden on application developers to consider the effect of how operations performed on one replica are witnessed and applied on others. To alleviate these challenges, we present a fundamentally different approach to programming in the presence of replicated state. Our insight is based on the use of invertible relational specifications of an inductively-defined data type as a mechanism to capture salient aspects of the data type relevant to how its different instances can be safely merged in a replicated environment. Importantly, because these specifications only address a data type's (static) structural properties, their formulation does not require exposing low-level system-level details concerning asynchrony, replication, visibility, etc. As a consequence, our framework enables the correct-by-construction synthesis of rich merge functions over arbitrarily complex (i.e., composable) data types. In this talk, I'll show that the use of a rich relational specification language allows us to extract sufficient conditions to automatically derive merge functions that have meaningful non-trivial convergence properties.

### Suresh Jagannathan

*Title:* Data-Driven Verification

*Abstract:* Despite decades of investigation, software systems remain vulnerable to defects.  A central reason why such systems cannot be constructed with the same degree of reliability as other engineered artifacts is the lack of automated tools that can synthesize meaningful specifications that can be used to offload the burden of correctness verification.  These issues are exacerbated in increasingly important domains such as machine learning where the sophisticated structure of neural control-based architectures poses significant challenges in reasoning about their operational behaviour.

This talk explores the promise of data-driven techniques as a means to overcome these challenges.  Viewing a software verifier as a source of data, providing examples, counterexamples, and input-output examples to construct hypothesis program specifications, we describe (a) SynthHorn, a verification framework that allows machine learning algorithms to interact with a verification engine to synthesize sophisticated specifications for real-world programming systems; and
(b) SynthML, a program synthesis framework that synthesizes programmatic specifications of complex reinforcement learning models, which can be used to guarantee that a neural controller will never violate a logical safety property, even when it is deployed in previously unobserved environments.  We argue that these instances offer compelling evidence that data-driven methods can help meaningfully improve the trustworthiness of modern-day software systems.


### Peter Braam

*Title:* PL and Specifications for Data Intensive Computing

*Abstract:* The design of computing for the massive Square Kilometer Array (SKA) radio telescope encountered severe difficulties in selecting execution environments such as domain specific languages.  In the talk I will explain the difficulties we encountered and suggest a new kind of specification methodology that, if implemented, should be more helpful and systematic in arriving at solutions for grand challenge compute problems.


### Ryan Newton

*Title*: Gibbon: Bend the code to the data

*Abstract*: In a typical data-processing program, the representation
 of data in memory is distinct from its representation on disk.  The
 program is forced to deserialize data in order to operate on it.  In
 the Gibbon project, we explore an alternative: the compiler
 transforms code to operate directly on dense representations of
 irregular data that are also suitable for persistent storage.  Gibbon
 is designed to enable fast traversals of tree data in particular.

 Gibbon compiles a pure input language, supporting recursive functions
 and algebraic datatypes. In this talk, we'll summarize the work on
 Gibbon and ongoing development. This includes Gibbon's IR, which
 extends a region calculus into a location calculus, employing a type
 system that tracks the byte-addressed layout of all heap values.  The
 Gibbon project's eventual goal is to integrate with GHC: to compile a
 subset of a Haskell program through Gibbon, while seamlessly calling
 that accelerated code from regular GHC programs utilizing the full
 library ecosystem.

### Lindsey Kuper

(This talk will be a recap of [a paper I presented at SNAPL in May](https://users.soe.ucsc.edu/~lkuper/papers/consistency-aware-solvers-snapl19.pdf).  If I have time, I'll edit the below abstract down to better tailor it to this specialist audience.)

*Title*: Toward Domain-Specific Solvers for Distributed Consistency

*Abstract*: To guard against machine failures, modern internet services store multiple _replicas_ of the same application data within and across data centers, which introduces the problem of keeping geo-distributed replicas _consistent_ with one another in the face of network partitions and unpredictable message latency. To avoid costly and conservative synchronization protocols, many real-world systems provide only _weak_ consistency guarantees (e.g., eventual, causal, or PRAM consistency), which permit certain kinds of disagreement among replicas.

There has been much recent interest in language support for specifying and verifying such consistency properties. Although these properties are usually beyond the scope of what traditional type checkers or compiler analyses can guarantee, _solver-aided languages_ are up to the task. Inspired by systems like [Liquid Haskell](https://dl.acm.org/citation.cfm?doid=2633357.2633366) and [Rosette](https://dl.acm.org/citation.cfm?doid=2594291.2594340), we believe that close integration between a language and a solver is the right path to consistent-by-construction distributed applications.  Unfortunately, verifying distributed consistency properties requires reasoning about transitive relations (e.g., causality or happens-before), partial orders (e.g., the lattice of replica states under a convergent merge operation), and properties relevant to message processing or API invocation (e.g., commutativity and idempotence) that cannot be easily or efficiently carried out by general-purpose SMT solvers that lack _native_ support for this kind of reasoning.

We argue that domain-specific SMT-based tools that exploit the mathematical foundations of distributed consistency would enable both more efficient verification and improved ease of use for domain experts. The principle of _exploiting domain knowledge for efficiency and expressivity_ that has borne fruit elsewhere -- such as in the development of high-performance domain-specific languages that trade off generality to gain both performance and productivity -- also applies here. Languages augmented with domain-specific, _consistency-aware_ solvers would support the rapid implementation of formally verified programming abstractions that guarantee distributed consistency. In the long run, we aim to democratize the development of such domain-specific solvers by creating a _framework for domain-specific solver development_ that brings new theory solver implementation within the reach of programmers who are not necessarily SMT solver internals experts.



