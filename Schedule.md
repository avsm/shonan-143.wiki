The schedule will be dynamic and frequently updated here, as common for these kinds of informal meetings. We start with a round of self-introductions. From experience, self-introductions are a good scheduling tool, if kept short and to the point.

We would like therefore to ask everyone to prepare a 5-7 minute self-introduction, with 1-5 slides beside the title slide. It will be interesting to see on these slides a brief summary of one or two examples of your work related to the topic of the seminar. How have you used programming languages for data-intensive applications and how satisfactory was the result and the overall experience?  It is particularly interesting to hear of the areas where your techniques could be useful but are not used for some reasons, or new problem domains you are interested in exploring. If you have challenges in mind, please do collect and mention them.

Please also record here the title and abstract of an optional 20-30--minute talk, expanding on your self-introduction, especially the part about challenges, wishes, and unsolved problems.  Since the seminar is meant to be discussion-oriented, most of the talks will be scheduled dynamically as the discussion progresses. The time for the talk (10-40 minutes) will be determined at scheduling time. Your flexibility is greatly appreciated.

## First Day

On the first day, we will statically schedule a few things to kick off the meeting, meant to give the overview of a field and introduce the terminology, to make sure we are all on the same page.  We are also planning a round of 5 minute 1:1 chats with all the attendees so we all get a chance to have a quick conversation at the beginning.  We'll plan to start at 9AM each day.

Since the overall topic is on bridging different layers of the software stack, we would like some **tutorials** on each of these different layers, e.g., language, systems, and databases/storage.  If you would like to give one during the week, then add an entry in the [tutorials section](#Tutorials).

Given the small size of the meeting, we aim to structure the days to have talks and tutorials in the morning with breakout discussions and summaries in the afternoon. We will allocate a portion of the morning of the first day to brainstorm collectively about what some of these topics might be and add them here.

## Tutorials

- Anil Madhavapeddy: Unikernels and MirageOS
- KC Sivaramakrishnan: Irmin: A Git-like distributed database in OCaml

## Talks

### Anil Madhavapeddy

*Title:* Osmose: An Architecture for Interspatial Communication

*Abstract:* Osmose is a new operating system designed to run on trillions of distributed devices, with a high degree of safety across the software stack and communications protocols between devices.  It raises a number of challenges about how to program disconnected, distributed devices with lots of data pooled around the world in enclaves rather than being centrally collated. I will discuss the overall architecture and motivation behind Osmose, describe the unikernel-based software stack, and raise some challenges around the communications methods.

### KC Sivaramakrishnan

*Title:* Merging across planets: Replicated Data Types on IPFS

*Abstract:* Mergeable Replicated Data Types (MRDTs) are a programming paradigm for distributed data stores that uses 3-way merge a la Git in order to resolve conflicting updates across replicas. Unlike CRDTs, MRDTs allow the developer to quickly implement new replicated data types by composing other MRDTs. MRDTs are also amenable to automated verification since the interesting merge semantics are captured in the *sequential* 3-way merge function. However, the 3-way merge imposes significant demands on the storage layer which needs to keep track of the causal history of the operations and efficiently store previous versions of the data structures. For this purpose, we utilize Irmin, a pure OCaml implementation of Git. We notice that Git remote protocol for synchronization across multiple nodes is not really suitable for MRDTs which generates a very large number of small objects. In this talk, I'll discuss some early work on using [Interplanetary File System (IPFS)](https://ipfs.io/), a peer-to-peer hypermedia protocol as a network layer for MRDTs on Irmin. If time permits, I will discuss [IPLD](https://ipld.io/), a unified data model for the web, and how it might make the problem of solving distributed garbage collection for MRDTs easier. 