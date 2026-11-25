# Overview

A rule is one Python module that defines a subclass of [`Rule`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/src/coding_best_practices_for_oss/core/rule.py), declares its metadata as class attributes, and implements a single method, `check(context)`, that returns a list of issues (an empty list means the check passed).

The framework handles everything around that method. An example can be found in [`missing_readme.py`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/src/coding_best_practices_for_oss/rules/documentation/missing_readme.py) (rule `DOC001`), the lifecycle is:

1. The engine loads the rule class and reads its metadata (`id`, `name`, `severity`, `scope`, `category`, `dependencies`, and so on).
2. The engine uses the `id`, `category` and `dependencies` to determine if the rule must be enabled or not, according to the [configuration](Configuration).
3. For each target the rule's `scope` covers (possible values: `PROJECT_SCOPE`, `FILE_SCOPE`), the engine builds a `context` object and calls `check(context)`.
4. The rule inspects the target through `context` and builds issues with `context.issue(...)`.
5. The engine collects the returned issues and reports them with the rule's severity, impacts and effort.

The rules return instances of the [`Issue`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/src/coding_best_practices_for_oss/core/issue.py) class which are afterwards rendered in the requested format.


# Anatomy of a rule module

Each rule lives in its own file [`rules`](/EOEPCA/coding-best-practices-for-oss-action/tree/main/src/coding_best_practices_for_oss/rules)`/<category>/<rule_name>.py`, where the folder matches the rule's `category` attribute (e.g. `documentation` for the rule in `missing_readme.py`).

A module has several module-level parts, before the class:

```python
from coding_best_practices_for_oss.core.issue import Impact, ImpactSeverity, SoftwareQuality
from coding_best_practices_for_oss.core.rule import PROJECT_SCOPE, Rule
from coding_best_practices_for_oss.utils.log_tools import getLogger

RULE_ID = "DOC001"

logger = getLogger(__name__, RULE_ID)

DESCRIPTION = """<p>A <code>README</code> file (md, rst, txt) should be included for project documentation and overview.</p>
"""
```

- **Imports.** `Rule` and a scope constant from `core.rule`; `Impact`, `ImpactSeverity` and `SoftwareQuality` from `core.issue`; `getLogger` from `utils.log_tools`.
  - It is not necessary to import the `Issue` class as the issue objects are created using `context.issue()`.
  - The [`utils`](/EOEPCA/coding-best-practices-for-oss-action/tree/main/src/coding_best_practices_for_oss/utils) folder contains shared modules with utility functions. Check the existing functions before writing new ones, and if a new function is generic enough, consider adding it to the shared modules (or in a new module).
  - If a rule requires non-standard libraries, make sure it is present in the dependencies in the [`pyproject.toml`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/pyproject.toml) file.
- **`RULE_ID`.** A module constant: a category prefix or abbreviation plus a three-digit number (see the [Validation Rules](Validation-Rules) page for the already used IDs). Define it once and reuse it for both the logger and the class `id`, so the two never drift apart. Add the rule description in the Wiki page.
- **`logger`.** Created with `getLogger(__name__, RULE_ID)`, which tags every log line with the rule id. Use the `logger` instance to produce homogeneous log traces.
- **`DESCRIPTION`.** An HTML fragment (that may contain basic formatting: `<p>`, `<pre>`, `<code>`, `<br>`, `<ul>`, etc.) explaining what the rule expects and why. It is shown to users in reports, so write it for a reader who has just received the issue. A longer description can add a compliant/non-compliant example in further `<p>` or `<pre>` elements.


# Rule class attributes

All metadata is declared as class attributes on the `Rule` subclass. They are read by the engine at startup.

Name the class `<Something>Rule` (e.g. `MissingReadmeRule`).

| Attribute | Type | DOC001 value | Purpose |
| --- | --- | --- | --- |
| `id` | str | `RULE_ID` (`"DOC001"`) | Unique rule identifier; always the module's `RULE_ID`. Rules may be enabled/disabled individually in the [configuration](Configuration). |
| `name` | str | `"Missing Documentation"` | Short human-readable title shown in reports. |
| `description` | str (HTML) | `DESCRIPTION` | Full explanation shown to users. |
| `default_severity` | str | `"MINOR"` | Severity used unless overridden by [configuration](Configuration). Accepted values: `INFO`, `MINOR`, `MAJOR`, `CRITICAL`, `BLOCKER`. |
| `category` | str | `"documentation"` | Grouping; matches the folder under `rules/`. Categories may be enabled/disabled in the [configuration](Configuration). |
| `scope` | constant | `PROJECT_SCOPE` | What one `check()` call covers. `PROJECT_SCOPE` = once per project folder; `FILE_SCOPE` = per file. |
| `effort_minutes` | int | `60` | Estimated time in minutes to fix one issue. |
| `impacts` | tuple of `Impact` | `(Impact(SoftwareQuality.MAINTAINABILITY, ImpactSeverity.MEDIUM),)` | Which software qualities the issue affects and how badly. |
| `dependencies` | List(str) | `[]` (default) | Tools or external services the rule depends on. For example: `["ai"]`. Dependencies may be enabled/disabled in the [configuration](Configuration). |


# Specific rules settings

Rules may support specific settings, to be provided in the [configuration](Configuration) file.

Examples that can be found in [`sample-config.yaml`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/examples/sample-config.yaml):

```yaml
rules:
  # ...
  LNG002:
    # Too many languages
    enabled: true
    severity: MINOR
    # Safety cap on number of files sent to the LLM (default: 20)
    max_files: 20
    # Number of lines to extract per file (default: 5)
    lines: 5
    # A null value means the corresponding severity is not used
    warning_threshold: 10
    error_threshold: 20
    critical_threshold: null
```

Besides `enabled` and `severity` values, the other settings are rule-specific.

These settings are available in the `context` object provided to the rule `check()` method. They may be obtained as follows:

```python
class TooManyLanguagesRule(Rule):
    # [...]

    def check(self, context):
        logger.debug("%s context: %s", self, context.rule_settings)
        # A None value means the corresponding severity is not used
        warning_threshold = context.rule_setting("warning_threshold", 10)
        error_threshold = context.rule_setting("error_threshold", None)
        critical_threshold = context.rule_setting("critical_threshold", None)
        # [...]
```


# Implementing check()

`check(self, context)` must return an empty list: `[]` when the target complies, or one issue per violation built with `context.issue(...)`. It must not raise any exception for a normal non-compliant project, and it should not print or write reports itself.

```python
class ImplementedRule(Rule):

    def check(self, context):
        logger.debug("%s context: %s", self, context.rule_settings)
        readme = context.find_file(*self.readme_names)
        if readme:
            logger.info("✅ %s found in folder %s", readme.name, context.display_path)
            return []

        logger.info("❌ README (md, rst, txt) file missing in folder %s", context.display_path)
        # No file to point at: the issue lands on the anchor file.
        return [context.issue(f"README (md, rst, txt) file missing in the '{context.display_path}' folder.")]
```

The structure to follow is: log the inputs, inspect, return early on success, otherwise log and return issues.

If the rule is complex, the code should be split into class methods.


## The context object

The [`context`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/src/coding_best_practices_for_oss/core/context.py) object provides utility functions:

| Member | What it gives you |
| --- | --- |
| `context.rule_setting`  | Property for obtaining a specific rule setting. See [Specific rules settings](#specific-rules-settings). |
| `context.rule_settings` | This rule's configuration (e.g. user overrides). Read options from here instead of hard-coding them. |
| `context.find_file(*names)` | The first existing file among `names` in the target folder, or a falsy value if none exists. The returned object has a `.name`. Pass candidates in order of preference. |
| `context.display_path` | The target's path formatted for messages and logs. |
| `context.issue(message)` | Builds an issue for this rule. Without a file argument it is attached to the target's anchor file. |


## Writing issue messages

- State the problem and where it is, in one sentence ending with a period: *README (md, rst, txt) file missing in the 'my-project' folder.*
- Include `context.display_path` of the offending file as this is relative to the root of the analysed folder.
- Return one issue per distinct violation, not one issue listing many, so each can be tracked and fixed separately.
- When the problem is in a specific file, attach the issue to that file rather than the anchor; check `context.issue`'s signature in the framework for the file and line arguments.


## Including an issue location

Next to the textual message, an issue may also contain the name (and path) of the file and, if applicable, a position in that file.

The `context.issue()` function supports different parameters to provide an issue location:

```python
# Single point in a file:
context.issue(message: str, file_path: str|Path|None, line: int|None, column: int|None)

# A range in a file:
context.issue(message: str, file_path: str|Path|None, line: int|None, end_line: int|None, column: int|None, end_column: int|None)

# Using a `Location` instance:
context.issue(message: str, file_path: str|Path|None, location: Location|None)

# Using an `AST` node instance:
context.issue(message: str, file_path: str|Path|None, node: asb.AST)
```

The `Location` class accepts a subset of the issue parameters:
- message, file_path, node, line, end_line, column, end_column

The `node` parameter of type `ast.AST` may be used in case the file has been parsed using the `ast` library and the issue location may be obtained from an AST node.


# Logging conventions

Every rule logs its inputs with level DEBUG and its outcome with level INFO, using the `logger` object so each line carries the rule id.

| Level | When | DOC001 example |
| --- | --- | --- |
| `debug` | On entry to `check()`, with the rule and its settings | `logger.debug("%s context: %s", self, context.rule_settings)` |
| `info` with ✅ | The target passes | `logger.info("✅ %s found in folder %s", readme.name, context.display_path)` |
| `info` with ❌ | The target fails, just before returning issues | `logger.info("❌ README (md, rst, txt) file missing in folder %s", context.display_path)` |

- Use `%s` placeholders with arguments, not f-strings, in log calls: formatting is skipped when the level is disabled.
- F-strings are fine in issue messages which are always built (INFO level). Avoid with other levels.
- Include `context.display_path` when appropriate for tracing a log line to the corresponding file or folder.


# Template and checklist

Copy this skeleton to start a new rule, then replace every `<...>` placeholder.

```python
# rules/<category>/<rule_name>.py
from coding_best_practices_for_oss.core.issue import Impact, ImpactSeverity, SoftwareQuality
from coding_best_practices_for_oss.core.rule import PROJECT_SCOPE, Rule
from coding_best_practices_for_oss.utils.log_tools import getLogger


RULE_ID = "<PREFIX><NNN>"

logger = getLogger(__name__, RULE_ID)

DESCRIPTION = """<p><What the project should do, and why.></p>
"""


class <Name>Rule(Rule):
    id = RULE_ID
    name = "<Short title>"
    description = DESCRIPTION
    default_severity = "<SEVERITY>"
    category = "<category>"
    scope = PROJECT_SCOPE
    effort_minutes = <minutes>
    impacts = (Impact(SoftwareQuality.<QUALITY>, ImpactSeverity.<LEVEL>),)
    dependencies = []

    def check(self, context):
        logger.debug("%s context: %s", self, context.rule_settings)

        # Inspect the target through `context`.
        compliant = ...

        if compliant:
            logger.info("✅ <what passed> in folder %s", context.display_path)
            return []

        logger.info("❌ <what failed> in folder %s", context.display_path)
        return [context.issue(f"<Problem> in the '{context.display_path}' folder.")]
```

Before opening a pull request:

- [ ] File is at `src/coding_best_practices_for_oss/rules/<category>/<rule_name>.py` and the folder matches `category`.
- [ ] `RULE_ID` is unique and uses the category prefix; `id = RULE_ID`.
- [ ] Logger is created with `getLogger(__name__, RULE_ID)`.
- [ ] `DESCRIPTION` is valid HTML and explains both the expectation and the reason.
- [ ] The mandatory attributes are set: `id`, `name`, `description`, `default_severity`, `category`, `scope`.
- [ ] Optional `impacts` is a tuple (trailing comma for a single impact).
- [ ] Optional `dependencies` is a list of strings.
- [ ] Tunable values (file names, thresholds) are class attributes, not literals inside `check()`.
- [ ] `check()` always returns a list: `[]` on success, issues created with `context.issue(...)` otherwise.
- [ ] DEBUG log on entry, ✅/❌ INFO log on outcome, `%s` formatting in log calls (no f-strings).
- [ ] Issue messages are one sentence, include the path, and end with a period.
- [ ] Tested on a compliant and a non-compliant sample project.
