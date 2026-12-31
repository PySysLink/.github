# Contributing to PySysLink

Thanks for your interest in PySysLink! Bug reports, fixes, documentation, example models and new blocks are all welcome.

These guidelines apply to all the repositories of the [PySysLink organization](https://github.com/PySysLink).

## Before you start

- **Small changes**, like fixes or documentation: send a pull request directly.
- **Larger changes**, like new features or changes of behavior: open an issue first, so that we can agree on the approach before you spend time on it. There are ideas in the [roadmap](https://pysyslink.readthedocs.io/en/latest/roadmap.html).
- **Questions**: open an issue, or write to [pellousabiaga@gmail.com](mailto:pellousabiaga@gmail.com).

PySysLink is maintained by one person, so an answer can take some time. If you have not had one after a couple of weeks, feel free to send a reminder.

## Where to make the change

| Change | Repository |
|---|---|
| Simulation engine and solvers | [PySysLinkBase](https://github.com/PySysLink/PySysLinkBase) |
| Basic blocks, low level or composed | [BlockLibrariesBasicBlocksBasicCpp](https://github.com/PySysLink/BlockLibrariesBasicBlocksBasicCpp) |
| Blocks in Python or C++, FMU, Ngspice, GHDL or communications | The `BlockTypeSupports...` repository of that type |
| Compilation of the models, configuration, scopes and default block palette | [PySysLinkToolkit](https://github.com/PySysLink/PySysLinkToolkit) |
| Block editor and VS Code extension | [PySysLinkEditor](https://github.com/PySysLink/PySysLinkEditor) |
| Packages of the engine, and tests with complete models | [PySysLinkBaseBundle](https://github.com/PySysLink/PySysLinkBaseBundle) |
| Documentation | [PySysLinkDocumentation](https://github.com/PySysLink/PySysLinkDocumentation) |
| Example models | [PySysLinkExamples](https://github.com/PySysLink/PySysLinkExamples) |

If you are not sure, open the issue in the repository that seems closest.

### New blocks

Blocks that are useful in many fields can be added to the basic blocks. More specialized ones are usually better as a separate plugin, in your own repository. You do not need permission for that, and the [Plugin Exception](https://github.com/PySysLink/PySysLinkBase/blob/main/PLUGIN_EXCEPTION.md) allows you to choose its license.

## Build and test

[Building and Contributing](https://pysyslink.readthedocs.io/en/latest/contributing.html) explains how to build and test each part.

## Code style

There is no enforced style for now, and the existing code is not completely consistent. Please:

- **Follow the code around your change**, especially its naming: `snake_case`, `camelCase` or `PascalCase`.
- **Write expressive code.** Names should explain what things are and do, without unnecessary abbreviations.
- **Avoid verbose comments.** Explain why something is done when it is not obvious, not what each line does.
- **Do not reformat or rename code that is not related to your change.** It makes the review harder.

## Pull requests

- Keep each pull request to one topic.
- Add tests for new features and fixes when it is possible, and check that the existing ones pass.
- Update the documentation if the behavior changes for the users.
- If the change needs several repositories, open one pull request in each one, and link them.

## Use of AI

You can use AI tools, but you are responsible for the result: review it, test it, and be able to explain it.

If you used an agentic workflow, where the AI edits the files or runs commands by itself, like Claude Code, Codex or the agent mode of Copilot, indicate in the pull request which models you used. It is not necessary for chat assistants, like ChatGPT on its web page.

## License of your contribution

You always keep the copyright of your work. There are two ways to contribute it, and the pull request template asks you to choose one.

### By default: Contributor License Agreement (CLA)

With the [CLA](https://github.com/PySysLink/.github/blob/main/CLA.md) you give the maintainer permission to use your contribution under any license, including proprietary ones. This allows changing the license of PySysLink in the future, or offering commercial licenses to support its development. In return, your contribution is also published under the open source license of the repository.

To accept it, mark its box in the pull request. It only applies to that pull request.

### Alternative: Developer Certificate of Origin (DCO)

The CLA may not be appropriate for every contribution. If you prefer to contribute only under the open source license of the repository, you can use the [DCO](https://developercertificate.org/) instead. This is especially reasonable for important contributions, where you may want to have a say in future license changes.

You can [write to me](mailto:pellousabiaga@gmail.com) to talk about it first, or create the pull request directly in this way:

1. Mark the DCO box in the pull request.
2. Sign off all the commits with `git commit -s`. It adds a line with your name and email:

   ```text
   Signed-off-by: Your Name <your.email@example.com>
   ```

Your contribution is then under the license of the repository, including the [Plugin Exception](https://github.com/PySysLink/PySysLinkBase/blob/main/PLUGIN_EXCEPTION.md) in the repositories that have it.

### In both cases

- If your employer may have rights over your work, get their permission first. If a company wants to contribute, write to me.
- If you include code from others, say where it comes from and its license.
- If the pull request has several authors, each one has to accept the CLA or sign off their commits.

## Reporting bugs

Open an issue in the repository of the part that fails, with the versions that you use, the smallest model that shows the problem, and the messages of the simulation. The issue template asks for all of it.

For security problems, follow the [security policy](https://github.com/PySysLink/.github/blob/main/SECURITY.md) instead.

## Behavior

Be respectful and constructive, and assume good intentions. Harassment and personal attacks are not accepted, and can result in a block from the organization.
