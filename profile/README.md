# PySysLink

PySysLink is an open source framework for the simulation of dynamic systems with block diagrams, inspired by tools like Simulink. The models are drawn in Visual Studio Code, their parameters are Python expressions, and they are simulated by an engine written in C++.

<<<<<<< HEAD
![Model of a DC motor with a PID controller](https://raw.githubusercontent.com/PySysLink/PySysLinkDocumentation/main/source/_static/media/dc_motor/diagram.png)

<p align="center"><img src="https://raw.githubusercontent.com/PySysLink/PySysLinkDocumentation/main/source/_static/media/dc_motor/speed.png" alt="Speed of the motor and its reference" width="55%"></p>
=======
**Documentation**: [https://pysyslink.readthedocs.io/en/latest/](https://pysyslink.readthedocs.io/en/latest/)

**Github Organization**: [https://github.com/PySysLink](https://github.com/PySysLink)


## What is PySysLink?
>>>>>>> 3ff23eebc73aec6c58949f557b1c78c332691063

**[Documentation](https://pysyslink.readthedocs.io/en/latest/)** · [First model](https://pysyslink.readthedocs.io/en/latest/getting_started.html) · [Examples](https://pysyslink.readthedocs.io/en/latest/continuous_systems.html) · [Block library](https://pysyslink.readthedocs.io/en/latest/block_library_reference.html)

<<<<<<< HEAD
## Features

- **Continuous and discrete systems** in the same model, with several solvers, also for stiff systems, and detection of events.
- **Python** for the parameters: a script can calculate them, read files or design a controller.
- **External code and co-simulation**: Python and C++ code, FMU files, SPICE circuits with Ngspice, and VHDL designs with GHDL.
- **Reusable models**, with subsystems and submodels that have their own parameters.
- **Text files** for the models, the options and the results, that can be reviewed and saved in a version control system.
- **Extensible**: new blocks can be written in Python and in C++, without changing the engine nor the editor.
=======
- **Define simulation models** using a visual block editor.
- **Run dynamic system simulations**, model physical systems, control loops, and cyber-physical architectures in a unified simulation engine.
- **Create and load plug-ins** for defining new blocks with greate flexibility.
- **Control simulations from Python**, using high-performance bindings to the C++ core.

## Key Features
>>>>>>> 3ff23eebc73aec6c58949f557b1c78c332691063

## Installation

<<<<<<< HEAD
PySysLink works in Linux, and in Windows with [WSL](https://learn.microsoft.com/windows/wsl/install). Its three parts are needed:
=======

## PySysLink Structure
>>>>>>> 3ff23eebc73aec6c58949f557b1c78c332691063

1. **Engine**: the package for your distribution, from the [releases of PySysLinkBaseBundle](https://github.com/PySysLink/PySysLinkBaseBundle/releases).
2. **Toolkit**: `pip install pysyslink-toolkit`, in a Python environment.
3. **Editor**: the extension [PySysLink](https://marketplace.visualstudio.com/items?itemName=PySysLink.pysyslink-editor) of VS Code.

The [installation](https://pysyslink.readthedocs.io/en/latest/installation.html) page has the complete steps. Then, build your [first model](https://pysyslink.readthedocs.io/en/latest/getting_started.html).

<<<<<<< HEAD
## Repositories
=======
![structure](./_static/media/compilation_and_simulation.drawio.png "PySysLink Structure")
>>>>>>> 3ff23eebc73aec6c58949f557b1c78c332691063

| Repository | Content |
|---|---|
| [PySysLinkEditor](https://github.com/PySysLink/PySysLinkEditor) | Extension of VS Code to draw the models |
| [PySysLinkToolkit](https://github.com/PySysLink/PySysLinkToolkit) | Python package that compiles the models and starts the simulations |
| [PySysLinkBaseBundle](https://github.com/PySysLink/PySysLinkBaseBundle) | Packages of the engine with all its plugins, and how to build them |
| [PySysLinkExamples](https://github.com/PySysLink/PySysLinkExamples) | Models of the examples of the documentation |
| [PySysLinkDocumentation](https://github.com/PySysLink/PySysLinkDocumentation) | Sources of the documentation |

The other repositories are the components of the engine, that are installed together with PySysLinkBaseBundle: [PySysLinkBase](https://github.com/PySysLink/PySysLinkBase) is the engine itself, each `BlockTypeSupports...` executes one type of block, and `BlockLibrariesBasicBlocksBasicCpp` has the basic blocks. They are described in [Architecture](https://pysyslink.readthedocs.io/en/latest/architecture.html).

## Contributing

<<<<<<< HEAD
Bug reports, fixes, documentation, example models and new blocks are welcome. The [contribution guidelines](https://github.com/PySysLink/.github/blob/main/CONTRIBUTING.md) explain where to make each change and how to send it, and [Building and contributing](https://pysyslink.readthedocs.io/en/latest/contributing.html) how to build and test each part.
=======
4. **Result Visualization**  
   - Back in VS Code, **PySysLinkEditor** reads the simulation outputs and renders plots or display blocks inline, giving you immediate feedback on your model’s behavior.

---

### Plugin Architecture

PySysLink’s power comes from its flexible plug‑in model, allowing you to extend both high and low‑level functionality without touching the core code:

![structure](../media/pysyslink_general_structure.drawio.png "PySysLink Structure")

>>>>>>> 3ff23eebc73aec6c58949f557b1c78c332691063
