## Installation

The installation process is automated by command-line scripts. Both scripts for Windows (PowerShell) and macOS/Linux/Windows downloads a binary file with CLI, copies it to user files and makes it available to run anywhere in the system from a command-line. The CLI supports macOS (both Apple Silicon and Intel), Linux (x86 and ARM64), and Windows.

```shell
# macOS / Linux / Windows (WSL)
curl -s https://get.simplelocalize.io/2.12/install | bash

# Windows (PowerShell)
. { iwr -useb https://get.simplelocalize.io/2.12/install-windows } | iex;
```

To change or update the CLI version, run the installation script with the desired version number in the URL, e.g.: 
- `https://get.simplelocalize.io/2.0.6/install` installs version 2.0.6 on macOS/Linux/Windows (WSL)
- `https://get.simplelocalize.io/2.0.6/install-windows` installs version 2.0.6 on Windows (PowerShell)

See [releases](https://github.com/simplelocalize/simplelocalize-cli/releases) for the list of available versions.

## Usage

The command-line tool offers several commands to execute. All of them requires Project API Key that is unique for each project. 
You can set `apiKey` in [configuration file](/simplelocalize-cli/wiki/Configuration-file), pass it as parameter with `--apiKey` or set it by environment variable `SIMPLELOCALIZE_API_KEY`.

```shell
simplelocalize [command] ...parameters
```

### Available commands:

- [`init`](/simplelocalize/simplelocalize-cli/wiki/Additional-commands) - creates a sample configuration file
- [`status`](/simplelocalize/simplelocalize-cli/wiki/Additional-commands) - gets translation project details
- [`upload`](/simplelocalize/simplelocalize-cli/wiki/Upload-translations) - uploads translation files or translation keys 
- [`download`](/simplelocalize/simplelocalize-cli/wiki/Download-translations) - downloads translation files
- [`auto-translate`](/simplelocalize/simplelocalize-cli/wiki/Auto%E2%80%90translate) - starts auto-translation jobs
- [`purge`](/simplelocalize/simplelocalize-cli/wiki/Additional-commands) - removes all translation, translation keys and languages from the project
- [`extract`](/simplelocalize/simplelocalize-cli/wiki/Additional-commands) - finds and extracts translation keys in your project files


Translation Hosting commands:

- [`pull`](https://github.com/simplelocalize/simplelocalize-cli/wiki/Translation-Hosting) - downloads translation files from translation hosting
- [`publish`](https://github.com/simplelocalize/simplelocalize-cli/wiki/Translation-Hosting) - publishes translations to translation hosting environment
