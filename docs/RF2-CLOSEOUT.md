# RiverFlow project scope and closeout

RiverFlow has **four categories and thirteen named areas**. The fixed area counts are **Toolchain 4, Systems 4, Products 2, and Lab 3**. The deepest ownership ID is `rf2/<category>/<area>/<component>`. A component can have versions, targets, or experiments recorded with it. CUDA code generation belongs to Native, GPU kernels belong to Compute, and an installable 3D application belongs to Applications.

## How the work flows

1. **Toolchain** defines the source and builds a target executable or a checked portable artifact.
2. **Systems** supplies the workload and the storage, memory, or hardware contract.
3. **Lab** verifies correctness, timing, and failure behavior under that contract.
4. **Products** packages the qualified result and checks that a new user can install and use it.
5. A failed test goes back to its primary owner with the original input, expected result, and exact artifact identity.

[Codebase map](CODEBASE.md) · [Platform direction and acceptance](RF2-EVERYWHERE.md) · [Contributor workflow](../CONTRIBUTING.md)

## Area-by-area status

This is a dated map of implemented scope and remaining work. Each exit describes the broader acceptance still needed for the named area. The original delivery and platform ledgers determine completion for their own scopes.

| Category and area | State and present evidence | Remaining exit condition |
| --- | --- | --- |
| **Toolchain / Language** | **Qualified Mac foundation.** Bounded Core, nested owned values, and versioned SDK imports have executable evidence. [Owned rows](OWNED-ROWS-0.46.md) · [SDK](SDK-PACKAGES-0.50.md) | Close the documented numerical and ownership contracts with independent boundary tests for both compiler modes. |
| **Toolchain / Bytecode** | **Scoped portable proof.** Bounded Core execution and WASM/byte-plan experiments exist. The research checkout also retains a cross-host portable artifact replay. [Core](NATIVE-CORE.md) · [Contract replay](CONTRACT-REPLAY-RESEARCH.md) | Freeze the supported portable format, verifier, and refusal contract and replay a distributable package on both declared hosts. |
| **Toolchain / Native** | **Mac qualified.** Isolated Linux x86-64 self-builds and ESP32-C3 emulator runs have separately scoped evidence. [Target matrix](RF2-EVERYWHERE.md#present-target-matrix) | Qualify a second general application package from clean install through independent execution, and retain a separate physical gate for firmware. |
| **Toolchain / Asm** | **Kernel prototype verified.** The RF² Q8 encoder reproduces the selected SIMD bytes. Host assembly still uses the upstream build tools. [Native compiler](../native/compiler/README.md) | Integrate the supported encoder forms into the documented toolchain entry point and qualify the resulting build and refusal path. |
| **Systems / Compute** | **Measured candidates.** Native graph workloads and Qwen3 Q8 have exact output controls. A repeatable full-run Qwen3 win and physical accelerator closure remain open. [Platform research](RF2-PLATFORM-RESEARCH.md) | Freeze a matched whole-workload result with independent correctness and repeated timing. Qualify physical timing and energy separately on the relevant implementation. |
| **Systems / RAM** | **Tested slices.** Native memory operations have equivalence and matched performance measurements. [Native memory](NATIVE-MEMORY-0.25.md) | Qualify a real end-to-end application under declared memory pressure, with allocation, failure, and cleanup charged. |
| **Systems / Storage** | **Tested persistence and build reuse.** Local typed persistence and incremental reuse have separate proofs. [Booking persistence](TYPED-BOOKING-0.45.md) · [Incremental builds](INCREMENTAL-BUILDS.md) | Finish the frozen held-out clean and edit–rebuild comparisons, with normal baseline reuse and recovery behavior included. |
| **Systems / Net** | **Scoped experimental work.** Reference research and network qualification gates exist. [MCP research bridge](MCP-RESEARCH.md) | Freeze a protocol and compatibility contract, then qualify a complete transfer on an authorized second host with interruption and restart controls. |
| **Products / Developer** | **Installable foundation.** Native packages, the Starter route, editor support, and learning Studio are documented. [First app](FIRST-APP.md) · [Studio](BOOKING-STUDIO.md) | Run clean installation and a first complete app with a new developer on the supported platforms. Qualify the general Systems Studio workflow separately. |
| **Products / Applications** | **Scoped releases.** Booking development packages and bounded native applications have end-to-end evidence. [Typed Booking](TYPED-BOOKING-0.45.md) · [Application epochs](APPLICATION-EPOCHS-0.49.md) | Freeze the advertised app catalogue and verify install, useful output, documented failures, and reopen or recovery on each supported package. |
| **Lab / Batcave** | **VM and boot proof.** Bounded VM tests and boot image contracts exist. [VM ownership](VM-OWNERSHIP-0.20.md) · [Boot contract](BOOT-CONTRACT-0.21.md) | Define the platform matrix and replay supported images, refusals, and cleanup on representative machines. Record physical boot separately from emulation. |
| **Lab / BASTION** | **Scoped replay proof.** Bounded execution and evidence contracts have native controls. [Evidence contract](EVIDENCE-CONTRACT.md) | Reproduce the release checks from pinned inputs, including refusal, interruption recovery, exclusive job ownership, and cleanup. |
| **Lab / Workbench** | **Working views.** The browser playground and learning Workbench run locally. The refreshed landing and status pages passed local navigation, a phone-width layout check, and the existing playground example. [Workbench verification](WORKBENCH-0.38-VERIFICATION.json) | Publish the reviewed build through the authorized owner, then recheck navigation, keyboard access, and delivered assets on GitHub Pages. |

## What 100% means

- **Fixed delivery checklist:** 11 of 12 accepted. The remaining recorded requirement is upstream GitHub Linguist recognition. The acceptance needs actual upstream evidence. [Delivery ledger](PROGRESS.md)
- **Platform direction:** eight original gates, with four active and four pending in the current ledger. Finishing the fixed delivery checklist does not finish these gates. [Machine-readable pipeline](PIPELINE.json)
- **Compute research:** the original hardware and architecture ledger is kept in the compute research checkout. Its scope is independent of the delivery checklist above.

For a stabilization closeout, freeze the intended software packages, reproduce their documented build and refusal contracts, run the clean-install checks, then publish a reviewed source revision using the authorized account. Keep external recognition, new devices, and hardware measurement open until their own acceptance evidence arrives. Give a new research idea an owner and a separate experiment before it enters a release checklist.
