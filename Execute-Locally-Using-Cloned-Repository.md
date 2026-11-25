The interest of executing the tool using a cloned repository is to be able to immediately test changes applied to the source code on local files. This can be used while fixing issues in the code, implementing new capabilities, or developing new validation rules.

## Preparation

The following steps should be executed in an empty folder, to avoid naming conflicts.

1. Create and activate a Python3 virtual environment

```bash
python3 -m venv venv
. venv/bin/activate
```

2. Clone the Repository

```bash
git clone https://github.com/EOEPCA/coding-best-practices-for-oss-action.git
```

3. Enter the repository folder and install the dependencies

```bash
cd coding-best-practices-for-oss-action/
pip3 install -e .
```

This also installs the application as a CLI tool.

4. Execute the CLI tool ...

```bash
python3 -m coding_best_practices_for_oss --help
```

5. ... or directly using the source repository

Enter the `src/coding_best_practices_for_oss` and execute the `cli.py` script:

```bash
cd src/coding_best_practices_for_oss
python3 cli.py --help
```

Executing the files in the repository allows testing the latest changes, not installed as a CLI tool.


## Configuration

The tool receives the following configuration:

- Command-line parameters (e.g. `--path-to-check /app`)
- Environment variables (e.g. `PATH_TO_CHECK=/app`)
- Configuration file (see example file `examples/sample-config.yaml`)

The `--help` parameter may be used to obtain the description of the command-line parameters:

```
> python3 -m coding_best_practices_for_oss --help

python3 -m coding_best_practices_for_oss --help
usage: coding-best-practices-for-oss [-h] [--path-to-check PATH_TO_CHECK] [--output-file OUTPUT_FILE]
                                     [--output-format {text,generic,sarif}]
                                     [--default-anchor-file DEFAULT_ANCHOR_FILE]
                                     [--config-file CONFIG_FILE] [--rules RULES]
                                     [--fail-on-issues] [--verbose] [--version]

Check whether a project complies with coding best practices.

options:
  -h, --help            show this help message and exit
  --path-to-check PATH_TO_CHECK
                        directory to check (default: .)
  --output-file OUTPUT_FILE
                        report file to write (default: coding-best-practices-report.json)
  --output-format {text,generic,sarif}
                        report format (default: generic)
  --default-anchor-file DEFAULT_ANCHOR_FILE
                        file the issues that are not tied to a source file point at (default: coding-best-practices-issues.md)
  --config-file CONFIG_FILE
                        YAML file for enabling/disabling and configuring rules, categories and dependencies
  --rules RULES         comma-separated list of the IDs of the rules to execute (e.g. LNG002,DOC001), default: all the enabled rules
  --fail-on-issues      exit with a non-zero status when issues are found
  --verbose             enable debug logging
  --version             show program's version number and exit
```


## Example Execution

Instructions for executing the library from the repository root folder:

```bash
# Create and activate a local virtual environment
python3 -m venv venv
. venv/bin/activate

# Install the dependencies (see pyproject.toml)
pip install -e .

# Adapt the configuration file as necessary:
# examples/sample-config.toml

# Configure `AI_MODEL` variables to apply rules relying on an AI model.
# The provider must expose an [OpenAI SDK](https://developers.openai.com/api/docs/libraries) compatible endpoint.
# Example:
export AI_MODEL_PROVIDER=Anthropic
export AI_MODEL_BASE_URL=https://api.anthropic.com/v1
export AI_MODEL_API_KEY=...
export AI_MODEL_NAME=claude-sonnet-4.6

python3 -m coding_best_practices_for_oss --path-to-check . --config examples/sample-config.yaml --output-format text
```