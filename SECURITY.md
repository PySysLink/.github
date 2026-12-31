# Security Policy

This policy applies to all the repositories of the [PySysLink organization](https://github.com/PySysLink).

## Reporting a problem

Do not open a public issue for a security problem. Write to [pellousabiaga@gmail.com](mailto:pellousabiaga@gmail.com) with:

- the part that is affected and its version,
- how to reproduce the problem, with a small model if it is possible, and
- what an attacker could do with it.

PySysLink is maintained by one person, so an answer can take some days. Please give time to publish a fix before making the problem public. You will be mentioned in the release that fixes it, unless you prefer not to be.

## Supported versions

Only the last version of each part is fixed.

## What to expect of a model

**A model can execute code in your computer, with your permissions.** This is part of how PySysLink works, and it is not a security problem by itself: the initialization script and the properties of the blocks are Python code, and there are blocks with Python code, C++ code and FMU files. The initialization script is executed when the model is opened in the editor, not only when it is simulated.

Before opening a model of someone else, review it as you would do with any other program.

The server of the OPC UA block does not have any security, as its [documentation](https://pysyslink.readthedocs.io/en/latest/blocks/core_BasicBlocksCommunication/OPCUAServer.html) says. Use it only in networks that you trust.
