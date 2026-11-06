# Overview

This table provides an overview of the rules implemented in the validation tool. The rules are sorted per category (Documentation, Language, Resilience, Security, etc.) and sequence number.

The columns provide the following information:
- "**ID**" is the rule unique identifier. Note that these are tool specific values not linked with other rules existing elsewhere.
- "**Source**" indicates where the rule has been initially mentioned (e.g. "PPT 2/9" refers to the second slide of an internal Powerpoint document).
- "**Dependencies**" indicates if the rule makes use of a third-party library, tool or service.
  - "**Internal**" dependencies are packaged in the tool and do not need to be taken care of.
  - "**External**" dependencies **must be provided separately and configured in the tool** for enabling the corresponding rules (e.g. "LLM" rules require the availability of an LLM accessible through OpenAI compatible API).
- The "**Added**" column indicates during which period the rule has been added to the tool.

Each rule is further described in the next section.

To contribute to the enhancement or implementation of the validation rules, please check the [Validation Rule Implementation](How-to-Implement-a-Validation-Rule) page.


|   ID   | Category / Rule                                                                                             | Source  |  Dependencies   |  Added  |
| :----: | ----------------------------------------------------------------------------------------------------------- | :-----: | :-------------: | :-----: |
|        | **DOCUMENTATION RULES**                                                                                     |         |                 |         |
| DOC001 | Directories should have README.md                                                                           | PPT 1/9 |        /        | 2026.Q3 |
| DOC002 | Document software dependencies and needs, installation/deployment, how to run, input data, expected outputs | PPT 1/9 | LLM (external)  |   WIP   |
| DOC003 | Shell scripts should include a comment at the top                                                           | PPT 1/9 |        /        | 2026.Q4 |
| DOC004 | Software should have embedded help                                                                          | PPT 1/9 | ast (internal)  | 2026.Q3 |
|        | **LANGUAGE RULES**                                                                                          |         |                 |         |
| LNG001 | Don’t use “exotic” languages                                                                                | PPT 2/9 | LLM (external)  | 2026.Q3 |
| LNG002 | Don’t use too many different languages                                                                      | PPT 2/9 | LLM (external)  | 2026.Q3 |
|        | **RESILIENCE RULES**                                                                                        |         |                 |         |
| RES001 | Use logging instead of print                                                                                | PPT 3/9 | ruff (internal) | 2026.Q3 |
| RES002 | Log the errors                                                                                              | PPT 3/9 | ast (internal)  | 2026.Q3 |
| RES003 | Handle exceptions gracefully                                                                                | PPT 3/9 | ruff (internal) | 2026.Q3 |


# Details

## DOC001 - Directories should have README.md

A `README` file should be included for project documentation and overview.

A file with one of these extensions is searched for in the project root folder: `md`, `rst`, `txt`, or without extension.


## DOC002 - Document, even briefly, software dependencies and needs, installation/deployment, how to run, input data, expected outputs

Software documentation should contain, even briefly, the following information:

* **Dependencies and needs**, possibly also programmatically (e.g. `requirements.txt` file, `Dockerfile`, etc.)
* **Installation/deployment instructions**, e.g. command to compile, build, create virtual environment ...
* **How to run the software**, including examples
* **Input data**, what is needed and how to access or create it
* **Expected output**, and how to open/read/understand it


## DOC003 - Shell scripts should include a comment at the top (after an optional shebang)

Any shell script should include a comment at the top.

The rule checks whether the shell scripts present in the analysed folders start with an optional shebang line and blank lines, followed by at least one mandatory comment line. The rest of the script (after the comment lines at the top) is not checked.

This is applied to:
* all files with a shell extension: `.sh .bash .csh .tcsh .ash .zsh .ksh .dash .fish`
* all files with no extension but starting with a shebang line that executes one of the above shells (e.g. `#!/bin/bash`).


## DOC004 - Software should have embedded help

This rule analyses Python scripts.

It first checks if a script looks like a CLI script (that is, has a `main()` function, or contains a  "`if __name__ == "__main__":`" guard).

If so, whether it supports a `--help` flag, detected via:

*    `argparse.ArgumentParser(...)` without `add_help=False` (argparse adds `--help` automatically by default)
* click's `@click.command` / `@click.group` without `add_help_option=False` (`click` also adds --help automatically by default)
* a manual/fallback case: the literal string "`--help`" appears anywhere in the source (e.g. hand-rolled `sys.argv` parsing)


## LNG001 - Don’t use “exotic” languages (in case of doubt, use Python)

To increase maintainability, it is advised to avoid using data formats and programming languages lacking adoption, documentation, or regular fixes and release cycles.

This rule uses an external LLM service for identifying the data formats and programming languages used in non-binary files present in the project folders and for classifying these languages depending on their popularity.

Least popular languages are considered as "exotic" and should be avoided.

Note: As different models may have a different "opinion" concerning the popularity of data formats and programming languages, they may generate slightly different responses.

This rule supports specific settings:

```yaml
# In the "rules" section of the configuration file
  LNG001:
    # Exotic languages
    # enabled: true
    # severity: MINOR
    # Safety cap on number of files sent to Claude (default: 20)
    max_files: 20
    # Number of lines to extract per file (default: 5)
    lines: 5
```


## LNG002 - Don’t use too many different languages

To increase maintainability, it is advised to avoid using too many different programming languages and data formats in the same project.

This rule supports specific settings:

```yaml
# In the "rules" section of the configuration file
  LNG002:
    # Too many languages
    # enabled: true
    # severity: MINOR
    # Safety cap on number of files sent to Claude (default: 20)
    max_files: 20
    # Number of lines to extract per file (default: 5)
    lines: 5
    # Thresholds (a null value means the corresponding severity is not used)
    warning_threshold: 10
    error_threshold: 20
    critical_threshold: null
```


## RES001 - Use logging instead of print

Calls to `print()` and `pprint()` but be banned. The Python `logging` library must be used instead.

This rule applies the following `ruff` rules internally:

* `T201` for print()
* `T203` for pprint()


## RES002 - Log the errors

The Python `logging` library should be used to report about progress and errors.

This rule uses the `ast` standard library to perform static check on the code.


## RES003 - Handle exceptions gracefully

All exceptions must be handled gracefully.

This rule applies the following `ruff` rules internally:

* No blind exceptions: BLE001 (flake8-blind-except)
* Silent error suppression: S110 (try-except-pass)
* Ignoring errors in loops: S112 (try-except-continue)
* Unqualified except blocks: E722 (bare-except)
* Broken finally blocks: B012 (jump-statement-in-finally, from flake8-bugbear)
