# Overview

This table provides an overview of the rules implemented in the validation tool. The rules are sorted per category (Documentation, Language, Resilience, Security, etc.) and sequence number.

The columns provide the following information:
- "**ID**" is the rule unique identifier. Note that these are tool specific values not linked with other rules existing elsewhere.
- "**Category / Name**" provides the rule names grouped per category (documentation, language, resilience, etc.)
- "**Dependencies**" indicates if the rule makes use of a third-party library, tool or service.
  - "**Internal**" dependencies are packaged in the tool and do not need to be taken care of.
  - "**External**" dependencies **must be provided separately and configured in the tool** for enabling the corresponding rules (e.g. "LLM" rules require the availability of an LLM accessible through OpenAI compatible API).
- The "**Added**" column indicates during which period the rule has been added to the tool.

Each rule is further described in the next section.

When specified, a "source" value indicates where the rule has been initially mentioned (e.g. "PPT 2/9" refers to the second slide of an internal Powerpoint document).

To contribute to the enhancement or implementation of the validation rules, please check the [Validation Rule Implementation](How-to-Implement-a-Validation-Rule) page.


|   ID   | Category / Name                                                                                             | Dependencies   |  Added  |
| :----: | ----------------------------------------------------------------------------------------------------------- | :-------------: | :-----: |
|        | **DOCUMENTATION RULES**                                                                                     |                 |         |
| DOC001 | Directories should have README.md                                                                           |        /        | 2026.Q3 |
| DOC002 | Document software dependencies and needs, installation/deployment, how to run, input data, expected outputs | LLM (external)  |   2026.Q4 |
| DOC003 | Shell scripts should include a comment at the top                                                           |        /        | 2026.Q4 |
| DOC004 | Software should have embedded help                                                                          | ast (internal)  | 2026.Q3 |
| DOC005 | Python classes and functions must have a docstring                                                          | ruff (internal)  | 2026.Q4 |
| DOC006 | Python docstrings must be correct and meaningful                                                            | LLM (external)  | 2026.Q4 |
|        | **LANGUAGE RULES**                                                                                          |         |                 |         |
| LNG001 | Don’t use “exotic” languages                                                                                | LLM (external)  | 2026.Q3 |
| LNG002 | Don’t use too many different languages                                                                      | LLM (external)  | 2026.Q3 |
|        | **RESILIENCE RULES**                                                                                        |         |                 |         |
| RES001 | Use logging instead of print                                                                                | ruff (internal) | 2026.Q3 |
| RES002 | Log the errors                                                                                              | ast (internal)  | 2026.Q3 |
| RES003 | Handle exceptions gracefully                                                                                | ruff (internal) | 2026.Q3 |
|        | **MAINTAINABILITY**                                                                                         |         |                 |         |
| MNT001 | Stale TODO comments                                                                                         | git (internal)  | 2026.Q4 |


# Details

## DOC001 - Directories should have README.md

(source: PPT 1/9)

A `README` file should be included for project documentation and overview.

A file with one of these extensions is searched for in the project root folder: `md`, `rst`, `txt`, or without extension.


## DOC002 - Document, even briefly, software dependencies and needs, installation/deployment, how to run, input data, expected outputs

(source: PPT 1/9)

Software documentation should contain, even briefly, the following information:

* **Dependencies and needs**: the software, libraries, services, hardware or accounts required to install or run the software, possibly also programmatically (e.g. `requirements.txt` file, `Dockerfile`, etc.).
* **Installation/deployment instructions**: the steps or commands to install, build, compile, deploy, or set up the environment (e.g. virtual environment, container).
* **How to run the software**: the command, entry point, API or user interface used to run or call the software, with its options.
* **Usage examples**: at least one concrete example of running or calling the software (command line, code snippet, request ...).
* **Input data**: the input data, files, parameters or configuration the software needs, and how to obtain or create them.
* **Expected output**: what the software produces (files, results, reports, return values, side effects) and how to read or use it.

At first, the rule verifies if expected information can be found in project files such as `README*`, `LICENSE*`, `requirements.txt`, `package.json`, etc. If so, the information is considered to be provided "programmatically" and the LLM is not prompted to search for it in the documentation.

To verify the presence of the remaining information, the rule collects documentation material from the project (`.md`, `.rst`, `.adoc`, etc.) and generates a prompt that is submitted to the LLM. The response is used to generate issues, if any are found.

The rule supports specific settings:

```yaml
rules:
  # ...
  DOC002:
    # Documentation content
    enabled: true
    severity: MINOR
    # Documentation files sent to the model per query (default: 8)
    max_files: 8
    # Documentation files analyzed in total (READMEs and docs/ first) (default: 40)
    max_total_files: 40
    # Characters sent per documentation file (default: 8000)
    max_chars: 8000
```


## DOC003 - Shell scripts should include a comment at the top (after an optional shebang)

(source: PPT 1/9)

Any shell script should include a comment at the top.

The rule checks whether the shell scripts present in the analysed folders start with an optional shebang line and blank lines, followed by at least one mandatory comment line. The rest of the script (after the comment lines at the top) is not checked.

This is applied to:
* all files with a shell extension: `.sh .bash .csh .tcsh .ash .zsh .ksh .dash .fish`
* all files with no extension but starting with a shebang line that executes one of the above shells (e.g. `#!/bin/bash`).


## DOC004 - Software should have embedded help

(source: PPT 1/9)

This rule analyses Python scripts.

It first checks if a script looks like a CLI script (that is, has a `main()` function, or contains a  "`if __name__ == "__main__":`" guard).

If so, whether it supports a `--help` flag, detected via:

* `argparse.ArgumentParser(...)` without `add_help=False` (argparse adds `--help` automatically by default)
* click's `@click.command` / `@click.group` without `add_help_option=False` (`click` also adds --help automatically by default)
* a manual/fallback case: the literal string "`--help`" appears anywhere in the source (e.g. hand-rolled `sys.argv` parsing)


## DOC005 - Python classes and functions must have a docstring

(source: PPT 3/9)

Public Python classes, methods and functions must be documented with a docstring, i.e. a triple-quoted string immediately following their declaration. Empty docstrings do not count.

This rule execuctes `ruff` limitting to the following rules:

- D101: Missing docstring in public class
- D102: Missing docstring in public method
- D103: Missing docstring in public function
- D106: Missing docstring in public nested class
- D419: Docstring is empty

Not applied by default but could be added if necessary:

- D100: Missing docstring in public module
- D104: Missing docstring in public package (`__init__.py`)
- D105: Missing docstring in magic method (`__repr__`, `__eq__`, ...)
- D107: Missing docstring in `__init__` (commonly documented in the class docstring)

Note: Ruff never reports private (`_name`) nor nested functions.


## DOC006 - Python docstrings must be correct and meaningful

(source: PPT 3/9)

The docstrings of Python classes, methods and functions must provide meaningful information (not a placeholder nor a paraphrase of the name) and must not contradict the code (parameters, return value, raised exceptions, behaviour).

This rule collects all the classes, methods and functions that have a docstring, with the signature and part of the code, and submits the result to an external LLM. The promps asks the LLM to check if the content of the doctrings matches the signatures and the code.


## LNG001 - Don’t use “exotic” languages (in case of doubt, use Python)

(source: PPT 2/9)

To increase maintainability, it is advised to avoid using data formats and programming languages lacking adoption, documentation, or regular fixes and release cycles.

This rule uses an external LLM service for identifying the data formats and programming languages used in non-binary files present in the project folders and for classifying these languages depending on their popularity.

Least popular languages are considered as "exotic" and should be avoided.

Note: As different models may have a different "opinion" concerning the popularity of data formats and programming languages, they may generate slightly different responses.

The rule supports specific settings:

```yaml
rules:
  # ...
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

(source: PPT 2/9)

To increase maintainability, it is advised to avoid using too many different programming languages and data formats in the same project.

The rule supports specific settings:

```yaml
rules:
  # ...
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

(source: PPT 3/9)

Calls to `print()` and `pprint()` but be banned. The Python `logging` library must be used instead.

This rule applies the following `ruff` rules internally:

* T201 for print()
* T203 for pprint()


## RES002 - Log the errors

(source: PPT 3/9)

The Python `logging` library should be used to report about progress and errors.

This rule uses the `ast` standard library to perform static check on the code.


## RES003 - Handle exceptions gracefully

(source: PPT 3/9)

All exceptions must be handled gracefully.

This rule applies the following `ruff` rules internally:

* BLE001: No blind exceptions (flake8-blind-except)
* S110: Silent error suppression (try-except-pass)
* S112: Ignoring errors in loops (try-except-continue)
* E722: Unqualified except blocks (bare-except)
* B012: Broken finally blocks (jump-statement-in-finally, from flake8-bugbear)


## MNT001 - Stale TODO comments

(source: PPT 3/9)

Comments such as `TODO` or `FIXME` mark work left undone. They must be resolved, or turned into tracked issues, instead of staying in the code for months.

The age of a comment is the date of the commit that last changed its line.

The rule depends on the availability of the `git` command. It may be disabled in the configuration (`dependencies.git.enabled: false`) and it is disabled automatically if the `git` command cannot be found.

It the path to check is not part of a git repository, an issue with severity `INFO` is generated and no checks are applied:

```
  - /tmp/coding-best-practices-issues.md
    The age of the TODO comments cannot be checked: the project is not in a git repository.
```

Internally, the rule uses plain code to search for comments containing `TODO`, `FIXME`, `XXX` or `HACK`. For each of them, it executes `git blame` to determine when the corresponding line has been committed for the first time. If the age is above a threshold, an issue is generated.

If no stale TODO comments can be found, an issue with severity `INFO` is generated, indicating the amount of such comments present in the code:

```
  - ../coding-best-practices-issues.md
    No TODO/FIXME/XXX/HACK comment older than 180 days (5 found)
```

The rule supports specific settings:

```yaml
rules:
  # ...
  MNT001:
    # Stale TODO/FIXME comments
    # enabled: true
    # severity: MINOR
    # Limit above which a warning is generated (default: 180)
    warning_threshold: 180  # days
    # Limit above which an error is generated (default: 365)
    error_threshold: 365  # days
    # Limit above which a critical issue is generated (default: null = ignored)
    critical_threshold: null  # days
```

In verbose mode, the list of checked TODO comments is logged:

```
2026-11-26 18:51:22  INFO    [MNT001] Found 5 TODO/FIXME/XXX/HACK comment(s) in 2 file(s)
2026-11-26 18:51:22  DEBUG   [MNT001] ✅ examples/sample-config.yaml:26: TODO comment is not committed yet (new)
2026-11-26 18:51:22  DEBUG   [MNT001] ✅ examples/sample-config.yaml:29: TODO comment is not committed yet (new)
2026-11-26 18:51:22  DEBUG   [MNT001] ✅ examples/sample-config.yaml:47: TODO comment is not committed yet (new)
2026-11-26 18:51:22  DEBUG   [MNT001] ✅ examples/sample-config.yaml:51: TODO comment is not committed yet (new)
2026-11-26 18:51:22  DEBUG   [MNT001] ✅ tests/test_cli.py:29: TODO comment is 7 days old
2026-11-26 18:51:22  INFO    [MNT001] ✅ No TODO/FIXME/XXX/HACK comment older than 180 days
2026-11-26 18:51:22  INFO    Done: 1 issue(s) found by 1 rule(s) on 168 file(s) in 0.05s
2026-11-26 18:51:22  INFO    Successfully saved: coding-best-practices-report.json
```
