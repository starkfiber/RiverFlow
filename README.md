# RF² RiverFlow

RiverFlow is a programming language with a compiler written in RiverFlow. Its Mac compiler emits ARM64 machine code directly. The native programs in this repository run without a Node, npm, Python, or C++ runtime. RiverFlow also provides a bounded native MCP interface for supported programs and application tools.

Created by **Ilangkhumanan Thirunavokkarasu** · Published by **SFE** · [MIT licence](LICENSE)

[Project site](https://starkfiber.github.io/RiverFlow/rf2/) · [Start here](docs/START-HERE.md) · [Releases](https://github.com/starkfiber/RiverFlow/releases) · [Learn RiverFlow](book/learning-edition-1/README.md) · [Contribute](CONTRIBUTING.md)

![RiverFlow](site/assets/riverflow-hero.png)

## Start with a working program

| I want to… | Start here |
| --- | --- |
| Install the native tools and build a program | [Package choices](docs/START-HERE.md#choose-a-package) · [First native application](docs/FIRST-APP.md) |
| Learn the language | [RiverFlow From Zero](book/learning-edition-1/README.md) · [Runnable examples](examples/README.md) |
| Try a native app | [Document workspace](examples/documents/README.md) · [Booking and Studio](docs/BOOKING-STUDIO.md) · [Number Lab](examples/number-lab-web/README.md) |
| Connect an AI host | [Native MCP setup](docs/START-HERE.md#connect-an-ai-host) |
| Follow RiverFlow’s game and 3D authoring work | [RF² EngineX](docs/ENGINEX.md) |
| Change the compiler or runtime | [Codebase map](docs/CODEBASE.md) · [Native compiler](native/compiler/README.md) · [Verification](tests/README.md) |

## How RiverFlow is organized

| Category | What it owns |
| --- | --- |
| **Toolchain** | Language, portable code, runtime, native targets, and instruction encoding |
| **Systems** | Compute, RAM, Storage, and Net research |
| **Products** | Developer tools and applications |
| **Lab** | Experiments, qualification, replay, and visualization |

The [codebase map](docs/CODEBASE.md) connects these categories to the actual source and build commands. The [capability map](docs/CAPABILITY-MAP.md) and [target matrix](docs/RF2-EVERYWHERE.md#present-target-matrix) distinguish the supported features, development candidates, and open platform work.

## Evidence and progress

[Documentation](docs/README.md) · [Scope and closeout](docs/RF2-CLOSEOUT.md) · [Delivery progress](docs/PROGRESS.md) · [Engineering history](docs/RESEARCH-HISTORY.md) · [Language inventory method](docs/LANGUAGE-REPORTING.md)
