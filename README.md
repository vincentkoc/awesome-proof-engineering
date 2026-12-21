# Awesome Proof Engineering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for **proof engineering**: building, maintaining, and scaling machine-checked proofs with proof assistants such as Lean, Rocq, Isabelle, Agda, HOL4, and F*.

It covers proof assistants and their libraries, proof repair and automation, machine learning and AI agents for theorem proving, large verified projects, and the books, courses, and communities that teach the craft.

## Contents

- [Proof Assistants](#proof-assistants)
- [Lean and Mathlib](#lean-and-mathlib)
- [Rocq and Isabelle Ecosystems](#rocq-and-isabelle-ecosystems)
- [Proof Engineering Practice](#proof-engineering-practice)
- [Automation and Hammers](#automation-and-hammers)
- [Machine Learning for Proofs](#machine-learning-for-proofs)
- [AI Agents for Proofs](#ai-agents-for-proofs)
- [Large Verified Projects](#large-verified-projects)
- [Courses and Books](#courses-and-books)
- [Communities](#communities)
- [Conferences and Workshops](#conferences-and-workshops)

## Proof Assistants

- [ACL2](https://www.cs.utexas.edu/~moore/acl2/) - Programming language, logic, and theorem prover for modeling and verifying software and hardware.
- [Agda](https://wiki.portal.chalmers.se/agda/pmwiki.php) - Dependently typed functional language and proof assistant based on Martin-Löf type theory.
- [F*](https://fstar-lang.org/) - Proof-oriented functional language with dependent types, effects, and SMT-backed automation.
- [HOL Light](https://hol-light.github.io/) - Minimal-kernel higher-order logic prover written in OCaml.
- [HOL4](https://hol-theorem-prover.org/) - Interactive theorem prover for higher-order logic, used to verify the CakeML compiler.
- [Idris](https://www.idris-lang.org/) - General-purpose functional language with first-class dependent types.
- [Isabelle](https://isabelle.in.tum.de/) - Generic proof assistant with the Isabelle/HOL logic, the Isar proof language, and Sledgehammer integration.
- [Lean 4](https://lean-lang.org/) - Dependently typed proof assistant and programming language developed by the Lean FRO.
- [Metamath](https://us.metamath.org/) - Minimalist proof language with a large database of formally verified mathematics.
- [Mizar](https://mizar.uwb.edu.pl/) - Proof checker with a declarative proof language and the Mizar Mathematical Library.
- [PVS](https://pvs.csl.sri.com/) - Mechanized environment for formal specification and verification from SRI.
- [ReMynd](https://remyndai.com) - Desktop app that gives your computer local photographic memory for you and your AI agents. Works with Claude Code, Codex, or any MCP agent on the free plan; local transcription and zero-retention cloud AI endpoints.
- [Rocq Prover](https://rocq-prover.org/) - Interactive theorem prover formerly known as Coq, used for verified software and formalized mathematics.

## Lean and Mathlib

- [Aesop](https://github.com/leanprover-community/aesop) - White-box proof search tactic for Lean 4.
- [Batteries](https://github.com/leanprover-community/batteries) - Extra data structures, tactics, and libraries that complement the Lean 4 core.
- [doc-gen4](https://github.com/leanprover/doc-gen4) - Documentation generator for Lean 4.
- [Equational Theories Project](https://teorth.github.io/equational_theories/) - Crowdsourced project to map implications among equational laws of magmas, with Lean-verified proofs.
- [Fermat's Last Theorem in Lean](https://github.com/ImperialCollegeLondon/FLT) - Multi-year Imperial College project to formalize a proof of Fermat's Last Theorem.
- [Lean Blueprint](https://github.com/PatrickMassot/leanblueprint) - Tool for planning large formalization projects with a dependency graph linked to Lean code.
- [Lean Community](https://leanprover-community.github.io/) - Hub for the Lean community with install guides, learning material, and Mathlib documentation.
- [Lean FRO](https://lean-fro.org/) - Focused research organization building and maintaining Lean 4.
- [Lean REPL](https://github.com/leanprover-community/repl) - Read-eval-print loop for Lean 4 that exchanges JSON, widely used by proof-search tools.
- [Lean Zulip](https://leanprover.zulipchat.com/) - Main chat for Lean users, Mathlib contributors, and Lean developers.
- [LeanSearch](https://leansearch.net/) - Natural-language search engine for Mathlib theorems.
- [Liquid Tensor Experiment](https://github.com/leanprover-community/lean-liquid) - Lean formalization of a key theorem of Clausen and Scholze on liquid vector spaces.
- [Loogle](https://loogle.lean-lang.org/) - Search engine for Lean and Mathlib definitions and theorems by name, type, or pattern.
- [Mathlib](https://github.com/leanprover-community/mathlib4) - Community-built library of formalized mathematics for Lean 4.
- [Polynomial Freiman-Ruzsa Conjecture](https://teorth.github.io/pfr/) - Collaborative Lean formalization of the PFR conjecture proof led by Terence Tao.
- [Reservoir](https://reservoir.lean-lang.org/) - Package registry for Lean projects built on Lake.
- [Verso](https://github.com/leanprover/verso) - Lean-based tooling for writing documentation, books, and papers with checked code.

## Rocq and Isabelle Ecosystems

- [Archive of Formal Proofs](https://www.isa-afp.org/) - Peer-reviewed collection of Isabelle proof developments.
- [Awesome Coq](https://github.com/rocq-community/awesome-coq) - Curated list of Coq and Rocq libraries, plugins, tools, and verification projects.
- [Coq-community](https://github.com/coq-community) - Community organization that maintains Coq and Rocq packages.
- [Iris](https://iris-project.org/) - Higher-order concurrent separation logic framework implemented in Rocq.
- [Mathematical Components](https://math-comp.github.io/) - Rocq library for formalized mathematics behind the proofs of the Four Color and Odd Order theorems.
- [Rocq Platform](https://github.com/rocq-prover/platform) - Distribution of the Rocq prover together with a curated set of libraries and plugins.
- [Verified Software Toolchain](https://vst.cs.princeton.edu/) - Separation logic and tools for proving C programs correct against CompCert semantics.

## Proof Engineering Practice

- [Baldur](https://arxiv.org/abs/2303.04910) - Whole-proof generation and repair with large language models for Isabelle/HOL.
- [Lean 4 Metaprogramming Book](https://leanprover-community.github.io/lean4-metaprogramming-book/) - Guide to writing tactics, elaborators, and macros in Lean 4.
- [Proof Engineering](https://proofengineering.org/) - Project page on building, maintaining, and scaling large proof-assistant developments.
- [Proof Repair across Type Equivalences](https://arxiv.org/abs/2010.00774) - Paper on automatically repairing proofs after changes to datatypes, implemented in the Pumpkin Pi plugin.
- [proofengineering-bib](https://github.com/proofengineering/proofengineering-bib) - BibTeX bibliographies for proof engineering papers.
- [PUMPKIN PATCH](https://github.com/uwplse/PUMPKIN-PATCH) - Coq plugin that repairs broken proofs by learning from a change in a proof.
- [Pumpkin Pi](https://github.com/uwplse/pumpkin-pi) - Coq plugin for proof repair across type equivalences.
- [QED at Large](https://arxiv.org/abs/2003.06458) - Survey of engineering of formally verified software by Talia Ringer, Karl Palmskog, Ilya Sergey, Milos Gligoric, and Zachary Tatlock.

## Automation and Hammers

- [CoqHammer](https://github.com/lukaszcz/coqhammer) - Automated reasoning hammer tool for Coq that calls external provers and reconstructs proofs.
- [Duper](https://github.com/leanprover-community/duper) - Superposition-based proof-search tactic for Lean 4.
- [E Prover](https://wwwlehre.dhbw-stuttgart.de/~sschulz/E/E.html) - Equational theorem prover for full first-order logic.
- [Lean-auto](https://github.com/leanprover-community/lean-auto) - Interface between Lean 4 and external automated provers, and a basis for hammer-style tactics.
- [Sledgehammer](https://isabelle.in.tum.de/website-Isabelle2024/dist/Isabelle2024/doc/sledgehammer.pdf) - User guide for Isabelle's Sledgehammer, which calls external provers to discharge proof goals.
- [Tactician](https://coq-tactician.github.io/) - Learning-based proof automation for Coq that predicts tactics from previously written proofs.
- [TPTP](https://tptp.org/) - Thousands of Problems for Theorem Provers library and the CASC competition infrastructure.
- [Vampire](https://vprover.github.io/) - Automated theorem prover for first-order logic with extensions to theories and higher-order logic.
- [Zipperposition](https://github.com/sneeuwballen/zipperposition) - Higher-order superposition prover, often used as a backend for proof assistant hammers.

## Machine Learning for Proofs

- [AI Achieves Silver-Medal Standard Solving International Mathematical Olympiad Problems](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) - DeepMind's announcement of AlphaProof and AlphaGeometry 2 at IMO 2024.
- [AlphaProof](https://www.nature.com/articles/s41586-025-09833-y) - Nature paper from Google DeepMind on reinforcement learning for olympiad-level formal proofs in Lean.
- [CoqGym](https://github.com/princeton-vl/CoqGym) - Dataset and learning environment for machine-learning-based theorem proving in Coq.
- [CoqPilot](https://github.com/JetBrains-Research/coqpilot) - VS Code extension that uses language models and other tools to generate Coq proofs.
- [DeepSeek-Prover-V2](https://github.com/deepseek-ai/DeepSeek-Prover-V2) - Open-weight Lean 4 prover models from DeepSeek trained with recursive subgoal decomposition.
- [Draft, Sketch, and Prove](https://arxiv.org/abs/2210.12283) - Paper on guiding formal theorem provers with informal proofs.
- [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) - DeepMind-curated collection of formalized statements of open and solved conjectures in Lean.
- [Generative Language Modeling for Automated Theorem Proving](https://arxiv.org/abs/2009.03393) - The GPT-f paper from OpenAI on transformer-based proof search in Metamath.
- [Goedel-Prover](https://github.com/Goedel-LM/Goedel-Prover) - Open-source Lean 4 prover trained with large-scale formal statement synthesis and expert iteration.
- [Lean Copilot](https://github.com/lean-dojo/LeanCopilot) - Tools for running language-model proof suggestion and search inside Lean 4.
- [LeanAgent](https://github.com/lean-dojo/LeanAgent) - Lifelong-learning agent for theorem proving in Lean.
- [LeanDojo](https://leandojo.org/) - Open toolkit and benchmark for learning-based theorem proving in Lean, including the ReProver retrieval-augmented prover.
- [miniF2F](https://github.com/facebookresearch/miniF2F) - Updated miniF2F benchmark of olympiad-level problems, with fixes and informal statements and solutions.
- [ProofNet](https://github.com/zhangir-azerbayev/ProofNet) - Benchmark for autoformalization and formal proving of undergraduate-level mathematics.
- [Proverbot9001](https://github.com/UCSD-PL/proverbot9001) - Neural proof synthesis tool for Coq.
- [PutnamBench](https://github.com/trishullab/PutnamBench) - Multilingual benchmark of Putnam competition problems formalized in Lean 4, Isabelle, and Coq.
- [Seed-Prover](https://github.com/ByteDance-Seed/Seed-Prover) - ByteDance Seed's Lean 4 prover for olympiad-level formal proofs.

## AI Agents for Proofs

- [Aristotle](https://www.harmonic.fun/aristotle/) - Harmonic's Lean-based AI system for formally verifying code and mathematical proofs.
- [Lean LSP MCP](https://github.com/oOo0oOo/lean-lsp-mcp) - MCP server that lets agents query Lean goals, diagnostics, and search tools through the language server.
- [lean4-skills](https://github.com/cameronfreer/lean4-skills) - Agent skills and commands for proving and maintaining Lean 4 projects.
- [LeanInteract](https://github.com/augustepoiroux/LeanInteract) - Python package for interacting with Lean 4 from code.
- [Pantograph](https://github.com/stanford-centaur/PyPantograph) - Python interface to Lean 4 for machine-learning-driven proof search and agent loops.
- [Rango](https://arxiv.org/abs/2412.14063) - Retrieval-augmented proof synthesis for Coq evaluated on a large project-level benchmark.

## Large Verified Projects

- [CakeML](https://cakeml.org/) - Verified implementation of a Standard ML dialect with a HOL4-verified compiler.
- [CompCert](https://compcert.org/) - Formally verified C compiler with a machine-checked Coq proof of semantic preservation.
- [Fiat Crypto](https://github.com/mit-plv/fiat-crypto) - Synthesis of correct-by-construction elliptic-curve arithmetic used in browsers and operating systems.
- [HACL*](https://github.com/hacl-star/hacl-star) - High-assurance cryptographic library verified in F*.
- [l4v](https://github.com/seL4/l4v) - Isabelle/HOL proofs for the seL4 microkernel.
- [Project Everest](https://project-everest.github.io/) - Effort to build a verified, drop-in replacement for the HTTPS stack, including TLS and cryptography.
- [seL4](https://sel4.systems/) - Formally verified high-assurance microkernel with proofs in Isabelle/HOL.
- [Vellvm](https://github.com/vellvm/vellvm) - Coq formalization of LLVM IR semantics and verified transformations.

## Courses and Books

- [Certified Programming with Dependent Types](https://adam.chlipala.net/cpdt/) - Book on practical Coq proof engineering and dependent types by Adam Chlipala.
- [Concrete Semantics](http://concrete-semantics.org/) - Textbook on programming language semantics and proof with Isabelle/HOL.
- [F* Tutorial](https://fstar-lang.org/tutorial/) - Book-style tutorial on proof-oriented programming in F*.
- [Formal Reasoning About Programs](https://adam.chlipala.net/frap/) - Book and course on formal proofs about programs in Coq by Adam Chlipala.
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) - Book on writing programs and proofs in Lean 4 for programmers.
- [Lean Game Server](https://adam.math.hhu.de/) - Collection of interactive Lean learning games.
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) - Tutorial on formalizing and proving mathematics with Lean and Mathlib.
- [Natural Number Game](https://adam.math.hhu.de/#/g/leanprover-community/nng4) - Interactive game that teaches Lean by proving facts about the natural numbers.
- [Programming and Proving in Isabelle/HOL](https://isabelle.in.tum.de/doc/prog-prove.pdf) - Tutorial on functional programming and proof in Isabelle/HOL.
- [Programming Language Foundations in Agda](https://plfa.github.io/) - Textbook introducing programming language theory and Agda together.
- [Software Foundations](https://softwarefoundations.cis.upenn.edu/) - Multi-volume Rocq-based series on logic, functional programming, program verification, and type systems.
- [The Mechanics of Proof](https://hrmacbeth.github.io/math2001/) - Introduction to proof-writing with Lean by Heather Macbeth.
- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) - Introductory book on dependent type theory and interactive proof in Lean 4.
- [Type-Driven Development with Idris](https://www.manning.com/books/type-driven-development-with-idris) - Book by Edwin Brady on programming with dependent types.
- [Xena Project](https://xenaproject.wordpress.com/) - Blog and community around Lean and formalized mathematics at Imperial College London.

## Communities

- [Isabelle Zulip](https://isabelle.zulipchat.com/) - Chat for Isabelle users and developers.
- [Lean Zulip Archive](https://leanprover-community.github.io/archive/) - Searchable public archive of the Lean Zulip.
- [Proof Assistants Stack Exchange](https://proofassistants.stackexchange.com/) - Question and answer site for proof assistants.
- [Rocq Discourse](https://discourse.rocq-prover.org/) - Forum for Rocq users and developers.
- [Rocq Zulip](https://rocq-prover.zulipchat.com/) - Chat for Rocq users and developers.

## Conferences and Workshops

- [AITP](http://aitp-conference.org/) - Conference on Artificial Intelligence and Theorem Proving.
- [CAV](http://i-cav.org/) - International Conference on Computer Aided Verification.
- [CICM](https://cicm-conference.org/) - Conference on Intelligent Computer Mathematics.
- [CPP](https://sigplan.org/Conferences/CPP/) - ACM SIGPLAN conference on Certified Programs and Proofs.
- [ITP](https://itp-conference.github.io/) - International Conference on Interactive Theorem Proving.
- [Lean Together](https://leanprover-community.github.io/lt2026/) - Virtual Lean community meeting; the 2026 edition ran 19-23 January 2026.

## Related Lists

- [awesome-lean-programming](https://github.com/saviorand/awesome-lean-programming) - Lean 4 libraries, tools, frameworks, and learning resources for programmers.
- [best-of-lean4](https://github.com/34j/best-of-lean4) - Ranked list of Lean 4 projects that updates automatically.
- [awesome-interactive-theorem-assistants](https://github.com/AI4Maths/awesome-interactive-theorem-assistants) - Interactive theorem provers and proof assistants.
- [awesome-formal-verification](https://github.com/vincentkoc/awesome-formal-verification) - Sibling list covering model checkers, SMT solvers, deductive verifiers, and industry use.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. This list is released under the [MIT License](LICENSE).
