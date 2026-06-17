Visual Studio Code Setup Note
========================================================================

Core Extensions
------------------------------------------------------------------------

 * Codex - OpenAI's coding agent <https://marketplace.visualstudio.com/items?itemName=openai.chatgpt>
 * Japanese Language Pack for Visual Studio Code <https://marketplace.visualstudio.com/items?itemName=ms-ceintl.vscode-language-pack-ja>
 * vscode-icons <https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons>

Python
------------------------------------------------------------------------

Required:

 * Python <https://marketplace.visualstudio.com/items?itemName=ms-python.python>
 * Pylance <https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance>
 * Ruff <https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff>
 * Mypy Type Checker <https://marketplace.visualstudio.com/items?itemName=ms-python.mypy-type-checker>

Optional:

 * Jupyter <https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter>

Do not install by default:

 * Black Formatter <https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter>
 * isort <https://marketplace.visualstudio.com/items?itemName=ms-python.isort>

Ruff should be configured per workspace when the project uses Ruff:

```jsonc
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  }
}

以下、外側の code block が壊れないように、Markdown 本文はインデント形式で再表示します。
Visual Studio Code Setup Note
========================================================================

Policy
------------------------------------------------------------------------

Use VS Code Settings Sync as the source of truth for user-wide settings.
Do not keep a separate stale copy of `settings.json` in this repository.

Prefer built-in VS Code features where they are sufficient.
Install extensions only when they provide a clear workflow benefit.

Main preferences:

 * Use Codex as the primary AI assistant.
 * Use Ruff for Python formatting, linting, and import sorting.
 * Use GitLens for blame/history annotations.
 * Use Git Graph for a rich commit graph, especially for private repositories.
 * Do not install WSL-related extensions on macOS.
 * Install remote/container extensions individually instead of using a broad extension pack.

Core Extensions
------------------------------------------------------------------------

 * Codex - OpenAI's coding agent <https://marketplace.visualstudio.com/items?itemName=openai.chatgpt>
 * Japanese Language Pack for Visual Studio Code <https://marketplace.visualstudio.com/items?itemName=ms-ceintl.vscode-language-pack-ja>
 * vscode-icons <https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons>

Python
------------------------------------------------------------------------

Required:

 * Python <https://marketplace.visualstudio.com/items?itemName=ms-python.python>
 * Pylance <https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance>
 * Ruff <https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff>
 * Mypy Type Checker <https://marketplace.visualstudio.com/items?itemName=ms-python.mypy-type-checker>

Optional:

 * Jupyter <https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter>

Do not install by default:

 * Black Formatter <https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter>
 * isort <https://marketplace.visualstudio.com/items?itemName=ms-python.isort>

Ruff should be configured per workspace when the project uses Ruff:

```jsonc
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  }
}
```

Put Ruff rules in `pyproject.toml` rather than user-wide VS Code settings.

Git
------------------------------------------------------------------------

 * GitLens <https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens>
 * Git Graph <https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph>

Use GitLens for:

 * Current line blame
 * File blame
 * File history
 * Commit hovers and CodeLens

Use Git Graph for:

 * Rich commit graph
 * Branch, tag, and merge history visualization
 * Private repositories without requiring GitLens Pro

GitLens Commit Graph is useful, but private repository support requires a paid plan or trial.
For free private-repository workflows, keep both GitLens and Git Graph.

Remote / Containers
------------------------------------------------------------------------

 * Remote - SSH <https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh>
 * Container Tools <https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers>

Do not install by default:

 * Remote Development <https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack>
 * Remote - WSL <https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl>
 * Remote - Tunnels <https://marketplace.visualstudio.com/items?itemName=ms-vscode.remote-server>
 * Docker <https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker>

Install remote extensions individually.
The Remote Development extension pack pulls in WSL and other features that are not needed on this macOS environment.

Infrastructure
------------------------------------------------------------------------

 * Ansible <https://marketplace.visualstudio.com/items?itemName=redhat.ansible>
 * Kubernetes <https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools>
 * YAML <https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml>
 * XML <https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml>

C / C++
------------------------------------------------------------------------

 * C/C++ <https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools>
 * CMake Tools <https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools>
 * Makefile Tools <https://marketplace.visualstudio.com/items?itemName=ms-vscode.makefile-tools>

Optional:

 * C/C++ Extension Pack <https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack>
 * Doxygen Documentation Generator <https://marketplace.visualstudio.com/items?itemName=cschlosser.doxdocgen>

Prefer installing the individual C/C++ extensions above.
The extension pack is convenient for initial setup, but not required once the needed extensions are known.

Languages / Web / Docs
------------------------------------------------------------------------

 * Go <https://marketplace.visualstudio.com/items?itemName=golang.go>
 * ESLint <https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint>
 * Stylelint <https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint>
 * HTMLHint <https://marketplace.visualstudio.com/items?itemName=htmlhint.vscode-htmlhint>
 * markdownlint <https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint>

Install these when the corresponding project config exists.
VS Code already includes strong built-in support for HTML, CSS, JavaScript, TypeScript, and Markdown basics.

Optional / Niche
------------------------------------------------------------------------

 * PDF Viewer <https://marketplace.visualstudio.com/items?itemName=mathematic.vscode-pdf>
 * TROFF Syntax <https://marketplace.visualstudio.com/items?itemName=ban.troff>

Removed / Not Default
------------------------------------------------------------------------

These used to be in the setup note, but are no longer default choices:

 * Black Formatter: Ruff is the default formatter.
 * isort: Ruff handles import sorting.
 * Remote Development: too broad for this macOS setup.
 * Remote - WSL: not used on macOS.
 * Remote - Tunnels: install only when explicitly needed.
 * Docker: replaced by Container Tools for the current setup.
 * EditorConfig for VS Code: install only if `.editorconfig` support is needed.
 * textlint: install only if the current writing workflow uses textlint.
 * vscode-pdf: install only if PDF preview inside VS Code is needed.
 * GitHub Copilot Labs: obsolete for the current AI workflow.

Fixes
------------------------------------------------------------------------

Legacy references:

 * <https://github.com/microsoft/vscode-remote-release/issues/937#issuecomment-514714615>
 * <https://gist.github.com/diablodale/54756043c395d712053cf0d50a86086a>

