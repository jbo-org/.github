<div align="center">
  <img src="https://raw.githubusercontent.com/jbo-org/.github/main/icons/jbo-org.svg" width="128" alt="The Predicate — JBO organization logo">
  <h1>jbo-org</h1>
  <p><strong>Explicit semantics. Deterministic execution. Portable software.</strong></p>
  <p>An open-source programming ecosystem inspired by Lojban.</p>
  <a href="https://samsoupsauce.github.io/jbocc/wiki/">Documentation &amp; live editor</a>
</div>

---

## What is JBO?

JBO is a general-purpose programming language inspired by the logical structure of Lojban. It is designed for humans and machines to express computational intent through explicit, formally defined syntax without sacrificing native performance or portability.

Its compiler, `jbocc`, supports multilingual input, allowing equivalent language keywords and symbolic or verbal operators to express the same program.

Our objective is not to eliminate formal syntax. It is to make formal syntax a natural way to communicate precise computational intent.

## The ecosystem

| Project | Description |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/jbo-org/.github/main/icons/jbocc.svg" width="48" alt=""> **[compiler](https://github.com/jbo-org/compiler)** | `jbocc`, the JBO/Lojban compiler. Multilingual input, explicit typing, native, WebAssembly and bare-metal compilation across dozens of targets. |
| <img src="https://raw.githubusercontent.com/jbo-org/.github/main/icons/graphics.svg" width="48" alt=""> **[graphics](https://github.com/jbo-org/graphics)** | A cross-platform OpenGL interface for JBO, written in pure JBO: desktop (GLFW3 + OpenGL 3.3), Android/Linux (OpenGL ES 2.0) and browser (WebGL). |
| <img src="https://raw.githubusercontent.com/jbo-org/.github/main/icons/commune.svg" width="48" alt=""> **[commune](https://github.com/jbo-org/commune)** | A multi-agent orchestration tool. |

## Engineering principles

- **Determinism:** Language constructs have explicit, predictable semantics.
- **Accessibility:** Formal programming should be readable, writable and speakable. Equivalent input representations must preserve meaning.
- **Portability:** Target-specific implementation details should not unnecessarily fragment application source code.
- **Efficiency:** Include only the machinery a program actually requires.
- **Interoperability:** Integrate with existing systems rather than requiring their wholesale replacement.
- **Practicality:** Eliminate procedure without purpose. Every abstraction should justify its existence.

## Built with JBO

Following the JBO v1.0.0 language freeze, our commitment is to implement the organization's projects in JBO itself, with `jbocc` as the foundational exception.

Our own tools will serve as real-world tests of the language, its standard library, its performance and its suitability for production software. Missing capabilities should be addressed through evidence, not novelty for its own sake.

## Get involved

We welcome contributions from programmers, language designers, embedded systems developers, Lojban enthusiasts and people working on AI-assisted software engineering.

- Report reproducible bugs and portability issues.
- Propose language or architectural changes through RFCs.
- Contribute tests, documentation, libraries and target support.
- Review implementations for correctness, efficiency and consistency with the language specification.

For substantial changes, discuss the design in the relevant repository before implementation. Changes should include appropriate tests and documentation. Human and AI-assisted contributions are held to the same engineering standards.

## Start exploring

Visit the [JBO documentation and interactive editor](https://samsoupsauce.github.io/jbocc/wiki/) to experiment with the language directly in your browser.

The ecosystem is under active development. Interfaces and repository locations may change before the v1.0.0 freeze.

---

<div align="center">
  <img src="https://raw.githubusercontent.com/jbo-org/.github/main/icons/predicate.svg" width="48" alt="The Predicate">
  <p><em>One language. Explicit meaning. No unnecessary machinery.</em></p>
</div>
