A scratch space for collaborative notes about the day's activity at Shonan.

# Day 1

## Introductions

### Oleg Kiselyov

- Generating code for HPC kernels (A Shonan Challenge)
- Language Integrated Query integration, how to integrate and optimise generated queries and output standard SQL
- Metcast - a practical use of some of these techniques to build a meteorological dissemination system
- Developed since 1999, people on-call to keep it operational
- Complicated high performance stream processing (windowing, multiple producer/consumer) with big and frequently updated data
- What can we effectively apply code generation to?

### Anil Madhavapeddy

### Ryan Newton

- Started with stream data at MIT tracking marmuts!
- Then working on monotonic data and instead of parallel reduction developed
  LVars for in-memory shared data structures modelled as lattices. Restricted
  interfaces that can ensure deterministic obsrevations
- Compact data: move from discontinuous subgraphs to compact regions, and now
  to fully serialized heaps where IO can be operated directly on.
- The Gibbon project is a mod to GHC that allows a subset of code to run
  _directly_ on the fully serialised heap.
- Also working on reproducible containers (cloudseal.io) which is important
  to data processing in order to provide machine independence.
