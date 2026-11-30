# Hi, I'm Wannes Vantorre

Systems programmer and AI developer in Bruges, Belgium.

[Website](https://wannesvantorre.com) | [LinkedIn](https://www.linkedin.com/in/wannes-vantorre) | [Email](mailto:vantorrewannes@gmail.com)

---

## About Me

I build efficient, reliable software with Rust, Go, Zig, Python, and C#. I enjoy designing algorithms, finding and removing bottlenecks, and making engineering trade-offs backed by real measurements.

Previously, I built AI retrieval tools and worked on automated testing at **Yields**, and developed file monitoring and malware scanning tools at **Jimber**. I graduated from Howest in Programming with a focus on C# and .NET.

I am currently looking for opportunities in systems programming and backend development.

---

## Languages

- **Rust:** Memory-safe systems, CLI tools, and reliable backend services built around zero-cost abstractions and clean ownership models.
- **Zig:** Low-level systems programming, manual memory management, allocation-free libraries, and direct C API integration.
- **Go:** High-throughput networking tools and concurrent backend services using goroutines and channels.
- **Python:** AI retrieval pipelines, scripting, automated testing, and rapid prototyping.
- **C# / .NET:** Application architecture, LINQ, Blazor, and structured backend development.
- **C / C ABI:** Native interoperability, FFI boundaries, and working directly with memory layouts.

---

## Core Skills and Engineering Focus

### Systems and Backend Development
- Predictable memory management, including fixed-memory and allocation-free designs.
- Linux file I/O, real-time file monitoring, and security-oriented tooling such as malware scanning.
- Streaming pipelines (`stdin`/`stdout`), low-overhead CLI tools, and clean C FFI interfaces.
- Designing systems with explicit space, speed, and reliability trade-offs.

### Algorithms and Data Compression
- High-throughput lossless compression and dictionary codec design, inspired by LZ4, Zstd, and Density.
- Approximate sequence matching and fast heuristics for problems like Longest Common Subsequence.
- Algorithmic complexity analysis, custom data structures, and cache-aware programming.

### AI Tooling and Automation
- Building practical AI retrieval tools and integrating them into production workflows.
- Automated test pipelines, regression testing, and tracking down concurrency issues.

### Performance Measurement and Profiling
- Reproducible end-to-end benchmarking on standard corpora (Silesia, enwik8, enwik9, HDFS logs) and micro-benchmarking suites like `zBench`.
- Monitoring RSS memory footprints, single-threaded throughput, and CPU cache effects to verify optimizations.

---

## Tooling and Workflow

- **Build Systems and Compilers:** Cargo, `zig build`, LLVM, GCC/Clang, .NET CLI.
- **Testing and Benchmarking:** Automated test pipelines, unit testing, `zBench`, and end-to-end CLI benchmark harnesses.
- **Operating System and Environment:** Linux (CachyOS), shell scripting, Git, and CLI-first workflows.
- **Language and Editor Tooling:** Tree-sitter, LSP, and custom editor integrations.

---

## Selected Projects

### [L&P](https://wannesvantorre.com/writeups/labels-and-primitives/)
*Combinatory Logic, Language Design*

A universal language built from 4 pulse lengths (`?`, `|`, `.`, `!`) for communicating with alien intelligence without assuming a shared alphabet, numbers, or convention for `1` and `0`. Starting from an unobserved bit, NAND, prefix application, and the Iota combinator, it derives the `I`, `K`, and `S` combinators, logic gates, exact probabilities, and Church numeral arithmetic.

### [Firetrail](https://github.com/VantorreWannes/firetrail)
*Zig, C*

A family of lossless streaming compressors inspired by Density, reaching 2.42 GB/s cold (and 2.72 GB/s with a trained dictionary) on HDFS logs by trading compression ratio for throughput. It runs with a flat 15 to 20 MB RSS memory footprint even on gigabyte-scale inputs. ([Writeup](https://wannesvantorre.com/writeups/firetrail/))

### [coslcs](https://github.com/VantorreWannes/coslcs)
*Zig, C API*

An approximate sequence matching library that trades optimal Longest Common Subsequence length for speed. Using a Closest Offset Sum heuristic, it stays allocation-free in constant memory, exposes a C API, and averages 32x faster than dynamic-programming LCS while retaining around 83% of the optimal subsequence length. ([Writeup](https://wannesvantorre.com/writeups/coslcs/))

---

## Get in Touch

If you are hiring for systems programming or backend roles, or just want to talk about performance, compression, or algorithms, feel free to reach out:

- Website: [wannesvantorre.com](https://wannesvantorre.com)
- LinkedIn: [linkedin.com/in/wannes-vantorre](https://www.linkedin.com/in/wannes-vantorre)
- Email: [vantorrewannes@gmail.com](mailto:vantorrewannes@gmail.com)