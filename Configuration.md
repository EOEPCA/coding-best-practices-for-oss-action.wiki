The tool is configured at two levels:

1. **Run parameters** decide *what* is checked and *how* the report is produced (folder to check, report format, AI model settings, verbosity, ...). They may also be used to refer to a *rule configuration* file and to specify the set of rules to apply. They are given as environment variables, command line options or GitHub Action inputs.
2. **Rule configuration** decides *which* rules are enabled and *how* each rule behaves (severity, thresholds, ...). It is given in a YAML configuration file, whose path is itself a run parameter (`CONFIG_FILE`).

---

## 1. Run parameters

### Three ways to provide the same parameters

Every parameter has one name per execution mode:

| Execution mode | How parameters are provided | Example |
| --- | --- | --- |
| Command line (Python) | Options, or environment variables | `--output-format text` or `export OUTPUT_FORMAT=text` |
| Docker container | Environment variables (e.g. from `setup.env`), or options appended to the image name | `--env-file setup.env` |
| GitHub Action | `with:` inputs of the workflow step | `output-format: 'generic'` |

All three modes run the same code. GitHub passes the action inputs to the container as environment variables (see the `env:` section of [`action.yml`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/action.yml)), and the environment variables become the defaults of the command line options.

### Parameter reference

| Environment variable | CLI option | Action input | Default | Description |
| --- | --- | --- | --- | --- |
| `PATH_TO_CHECK` | `--path-to-check` | `path-to-check` | `.` | Folder to check. In a container it is relative to `/github/workspace`, the mounted folder. |
| `OUTPUT_FILE` | `--output-file` | `output-file` | `coding-best-practices-report.json` | Report file. With the `text` format, a `.json` extension is automatically replaced with `.txt`. |
| `OUTPUT_FORMAT` | `--output-format` | `output-format` | `generic` | `text` (human readable), `generic` (SonarQube generic issue format) or `sarif` (SARIF 2.1.0). An unknown value falls back to `generic` with a warning. |
| `DEFAULT_ANCHOR_FILE` | `--default-anchor-file` | `default-anchor-file` | `coding-best-practices-issues.md` | File that issues not tied to a source file point at, e.g. a missing README. Created in the checked folder when an issue needs it, because SonarQube and SARIF importers require the file to exist. |
| `CONFIG_FILE` | `--config-file` | `config-file` | *(none)* | Rule configuration file (see [section 2](#2-rule-configuration-file)). Without it, every rule is enabled with its default settings. |
| `RULES` | `--rules` | `rules` | *(all enabled rules)* | Comma-separated list of rule IDs to execute, e.g. `LNG002,DOC001`. IDs are case-insensitive. An unknown ID stops the run with exit code 1 and lists the valid IDs. The configuration file still applies, so a selected rule that is disabled does not run. |
| `VERBOSE` | `--verbose` | `verbose` | `false` | `true` enables debug logging. |
| — | `--fail-on-issues` | — | off | Exit with code 2 when issues are found, e.g. to fail a CI job. |
| `AI_MODEL_ENABLED` | — | — | `true` | `false` disables every rule that relies on an AI model. |
| `AI_MODEL_PROVIDER` | — | `ai-model-provider` | *(empty)* | Free name of the provider, e.g. `Anthropic`, `Google`, `Ollama`. |
| `AI_MODEL_BASE_URL` | — | `ai-model-base-url` | *(empty)* | Endpoint compatible with the OpenAI SDK, e.g. `https://api.anthropic.com/v1`. |
| `AI_MODEL_API_KEY` | — | `ai-model-api-key` | *(empty)* | API key (any non-empty string for Ollama). |
| `AI_MODEL_NAME` | — | `ai-model-name` | *(empty)* | Model name, e.g. `claude-sonnet-4.6`, `gpt-4o`, `qwen2.5-coder:14B`. |

Run `python3 -m coding_best_practices_for_oss --help` if you are using the CLI version.

**Exit codes:** `0` means success. `1` means the folder is invalid, an unknown rule ID was given, or the report could not be written. `2` means issues were found and `--fail-on-issues` is set.


> Paths in a container (`CONFIG_FILE`, `OUTPUT_FILE`, `PATH_TO_CHECK`) are relative to `/github/workspace`. The configuration file must therefore be inside the mounted folder.


### AI model settings

Rules that rely on an AI model need `AI_MODEL_ENABLED` to be `true` and `AI_MODEL_BASE_URL`, `AI_MODEL_API_KEY` and `AI_MODEL_NAME` to be set. When one of them is missing, or `AI_MODEL_ENABLED=false`, these rules are disabled with a warning, unless the `ai` dependency is explicitly disabled in the configuration file.

In a GitHub workflow, keep the API key in a secret, for example: `ai-model-api-key: '${{ secrets.CBP4OSS_AI_MODEL_API_KEY }}'`.

---

## 2. Rule configuration file

The configuration file is a YAML file with three optional top-level sections. [`examples/sample-config.yaml`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/examples/sample-config.yaml) is a complete example.

```yaml
rules:          # settings per rule, keyed by rule ID
  DOC001:
    enabled: true
    severity: MAJOR
  LNG002:
    warning_threshold: 10
    error_threshold: 20
    critical_threshold: null

categories:     # enable/disable all the rules of a category at once
  documentation:
    enabled: true

dependencies:   # enable/disable all the rules using a tool or service at once
  ai:
    enabled: false
  ruff:
    enabled: true
```

### Which rules are applied

A rule is applied only if **all** of the following allow it:

1. its own entry in `rules:` (`enabled`, default `true`),
2. its category in `categories:` (`enabled`, default `true`),
3. each of its dependencies in `dependencies:` (`enabled`, default `true`),
4. the optional `RULES` / `--rules` parameter, when set.

Anything that is not mentioned is enabled. Disabled rules are listed in the log with the message `Rule '...' is disabled by the configuration`.

### Settings common to all rules

| Key | Values | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `true`, `false` | `true` | Whether the rule is enabled. |
| `severity` | `INFO`, `MINOR`, `MAJOR`, `CRITICAL`, `BLOCKER` (case-insensitive) | rule default | Severity of the issues the rule reports. |

### Categories

Categories are matched case-insensitively against each rule's category, for example:

| Category | Rules |
| --- | --- |
| `documentation` | DOC001, DOC003, DOC004 |
| `programming` | LNG001, LNG002, RES001, RES002, RES003 |

The category of a rule is set in class variable `category`, for example:

```python
class HandleExceptionsRule(Rule):
    id = RULE_ID
    name = "Handle exceptions gracefully"
    description = DESCRIPTION
    default_severity = "MAJOR"
    category = "programming"    # -- Rule category
    dependencies = ["ruff"]
    # ...
```

### Dependencies

For example:

| Dependency | Rules | Automatically disabled when |
| --- | --- | --- |
| `ai` | LNG001, LNG002 | `AI_MODEL_ENABLED=false`, or `AI_MODEL_BASE_URL`, `AI_MODEL_API_KEY` or `AI_MODEL_NAME` is empty |
| `ruff` | RES001, RES003 | the `ruff` Python package is not installed |

The dependencies of a rule are set in class variable `dependencies`, for example:

```python
class HandleExceptionsRule(Rule):
    id = RULE_ID
    name = "Handle exceptions gracefully"
    description = DESCRIPTION
    default_severity = "MAJOR"
    category = "programming"
    dependencies = ["ruff"]     # -- Rule dependencies
    # ...
```

### Rule reference

In the configuration file and in the `RULES` parameter, the validation rules are identified using their unique 6-character identifier (e.g.: `LNG001`, `RES002`, etc.).

The unique identifier of a rule is set in class variable `id`.

### Rule specific settings

Some rules accept specific settings (as in the configuration of `LNG002`, above). See the [Validation Rules page](Validation-Rules) for the details.
