# Awesome Rattle

Projects built with [Rattle](https://github.com/anthropics/rattle), Anthropic’s experimental systems language. Pick a task below or follow a **Source** link straight to the implementation.

**New to Rattle?** Read the [language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) and [AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md). To run the examples, follow the [x86-64 Linux build instructions](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source).

> Anthropic describes this release as an unmaintained research preview with known gaps. Use trusted inputs in experiments. Avoid production use.

The first review on 28 December 2026 covered documentation and selected source files. We haven't run the listed projects or reproduced their proofs. Each entry explains a limit worth knowing. [How we choose best picks](CONTRIBUTING.md#what-gets-in).

<!-- projects:start -->

## What do you want to do?

10 projects, 4 of them best picks.

- [Learn to read a proof](#learn-to-read-a-proof) (2)
- [Run a language model](#run-a-language-model) (1)
- [Store data and serve requests](#store-data-and-serve-requests) (2)
- [Compress data and render images](#compress-data-and-render-images) (3)
- [Write and review Rattle](#write-and-review-rattle) (2)

## Learn to read a proof

Start with a comparison, then follow a compiler from an expression to executable bytes.

### Best picks

- [Exprc](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc) — Compile a stack expression into a Linux executable and compare its output with the interpreter. *Start here to see how a contract connects source expressions to x86 instructions.* Targets Linux. The result assumes the modelled process can write to stdout. [Source](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/src/lib.rt)

### More

- [Two-byte maximum](https://github.com/anthropics/rattle/tree/main/rattle/tests/programs/separate/a) — Follow a comparison of two unsigned bytes from its implementation to the proof for each branch. Targets Linux. This example covers one small contract. [Source](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/separate/a/src/lib.rt)

## Run a language model

Look inside the arithmetic used for inference.

### Best picks

- [llm.rattle](https://github.com/bruce3401/llm.rattle) — Generate text with a small Llama model and inspect the vectorized INT8 dot product. *Useful for separating arithmetic guarantees from model behaviour.* Targets Linux. The dot product has an exactness proof. The tokenizer and sampler rely on tests. [Source](https://github.com/bruce3401/llm.rattle/blob/main/dot/src/lib.rt)

## Store data and serve requests

See which properties a database or network library checks.

### Best picks

- [QEDB](https://github.com/relationalproof/qedb) — Explore a SQL database with a B+ tree, write-ahead logging and snapshot isolation. *Compare recovery checks with the SQLite compatibility suite.* Targets Linux. The contracts cover selected operations such as log offsets. SQL compatibility is tested separately. [Source](https://github.com/relationalproof/qedb/blob/main/src/tree.rt)

### More

- [RattleWire](https://github.com/relationalproof/RattleWire) — Handle HTTP GET requests and WebSocket messages from a server or an existing event loop. Targets Linux. HTTP support is limited to bodyless GET requests. Protocol proofs are partial. [Source](https://github.com/relationalproof/RattleWire/blob/main/wire-core/src/fragments.rt)

## Compress data and render images

Compare straightforward code with optimized implementations.

### Best picks

- [Rattle zlib](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib) — Compare three compressors and decompressors against a shared specification. *Study how to optimize a codec while keeping the same round-trip guarantee.* Targets Linux. Round-trip correctness alone says nothing about compression ratio. [Source](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/zip/src/lib.rt)

### More

- [Rattle ray tracer](https://github.com/anthropics/rattle/tree/main/rattle/examples/ray_tracer) — Render five scenes with a reference implementation or a parallel renderer using SIMD. Targets Linux. Convergence does not bound the error of an individual image. [Source](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/fast/src/lib.rt)
- [rattle-png](https://github.com/image-rt/rattle-png) — Encode and decode 8-bit RGB and RGBA images with a command-line tool. Targets Linux. **No licence found.** Filter reversibility covers one stage. Files with ancillary chunks are rejected. [Source](https://github.com/image-rt/rattle-png/blob/main/png/src/predict.rt)

## Write and review Rattle

These tools work with Rattle code. Their implementations use other languages.

- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) — Compare two revisions for weaker guarantees and newly trusted assumptions. The Python scanner can miss indirect changes. Only the optional proof mode invokes Rattle. [Source](https://github.com/dhruvildarji/rattle-audit/blob/main/rattle_audit/__main__.py)
- [rattlekit](https://github.com/ohernandezdev/rattlekit) — Navigate Rattle definitions and view proof goals in an editor with language server support. Compiler diagnostics require a working Rattle setup. [Source](https://github.com/ohernandezdev/rattlekit/blob/main/crates/rattlekit-core/src/lib.rs)
- [contract-diff](https://github.com/Zdgsd/rattle-pm/tree/main/contract-diff) — Diffs two AnTT proofs and reports which proof obligations changed or weakened between releases. Only compares proof structure; does not judge which proof is stronger. [Source](https://github.com/Zdgsd/rattle-pm/tree/main/contract-diff)
- [contract-mutate-rt](https://github.com/Zdgsd/rattle-pm/tree/main/contract-mutate-rt) — Plants 288 mutants into rattle-json's verified functions and reports which ones the contracts catch. Measures contract strength, not implementation correctness. [Source](https://github.com/Zdgsd/rattle-pm/tree/main/contract-mutate-rt)

<!-- projects:end -->

## Suggest a project

[Suggest a project](https://github.com/ashutoshpw/awesome-rattle/issues/new?template=project-request.yml) or [send a pull request](CONTRIBUTING.md). Include a source file and explain what the tests or proofs cover.

## About this list

An independent companion to [Awesome Blood](https://github.com/ashutoshpw/awesome-blood). For more community resources, see [rattlelang/awesome-rattle](https://github.com/rattlelang/awesome-rattle). This catalogue is [CC0](LICENSE). Each project retains its own licence.
