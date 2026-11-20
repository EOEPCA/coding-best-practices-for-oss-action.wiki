The tool is available as a pre-built Docker image with all its internal dependencies installed.

Refer to [Docker Hub](https://hub.docker.com/r/eoepca/coding-best-practices-for-oss) for the latest available version (tagged with either a date or a version number).

The tool uses environment variables for its high-level configuration, and a configuration file for a refined control of the rules to be applied.

Environment variables:

|        Name         |                             Description                             |              Default              |
| ------------------- | ------------------------------------------------------------------- | --------------------------------- |
| PATH_TO_CHECK       | Relative to /github/workspace                                       | .                                 |
| OUTPUT_FILE         | Report file name                                                    | coding-best-practices-report.json |
| OUTPUT_FORMAT       | Report format: 'text' (human readable), 'generic' (SonarQube compatible) or 'sarif'     | text          |
| DEFAULT_ANCHOR_FILE | Default anchor file, used for issues not related to a specific file | coding-best-practices-issues.md   |
| CONFIG_FILE         | Rules configuration file                                            | examples/sample-config.yaml       |
| RULES               | Comma-separated IDs of the rules to execute (e.g. LNG002,DOC001)    | (all the enabled rules)           |
| VERBOSE             | Enable debug logging: 'true', 'false'                               | false                             |
| AI_MODEL_ENABLED    | Whether an external AI model ([OpenAI API](https://developers.openai.com/api/reference/overview/) compatible) must be used   | true                              |
| AI_MODEL_PROVIDER   | AI model provider name (free string)                                | Ollama                            |
| AI_MODEL_BASE_URL   | AI model service endpoint                                           | http://hostname:11434/v1          |
| AI_MODEL_API_KEY    | AI model API key (any string for Ollama)                            | ollama                            |
| AI_MODEL_NAME       | AI model name                                                       | llama3                            |


The `AI_MODEL_*` variables are only necessary if AI model integration is enabled (`AI_MODEL_ENABLED=true`).

If AI model integration is disabled, the rules that rely on the availability of an LLM are automatically disabled.

Example configuration for major AI model providers:

|               Anthropic / Claude               |
| ---------------------------------------------- |
| AI_MODEL_PROVIDER=Anthropic                    |
| AI_MODEL_BASE_URL=https://api.anthropic.com/v1 |
| AI_MODEL_API_KEY=\<key\>                       |
| AI_MODEL_NAME=claude-sonnet-4.6                |

|              OpenAPI / ChatGPT              |
| ------------------------------------------- |
| AI_MODEL_PROVIDER=OpenAPI                   |
| AI_MODEL_BASE_URL=https://api.openai.com/v1 |
| AI_MODEL_API_KEY=\<key\>                    |
| AI_MODEL_NAME=gpt-4o                        |

|                              Google / Gemini                              |
| ------------------------------------------------------------------------- |
| AI_MODEL_PROVIDER=Google                                                  |
| AI_MODEL_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai |
| AI_MODEL_API_KEY=\<key\>                                                  |
| AI_MODEL_NAME=models/gemini-2.5-flash                                     |

|               Microsoft / Copilot / Azure               |
| ------------------------------------------------------- |
| AI_MODEL_PROVIDER=Microsoft                             |
| AI_MODEL_BASE_URL=https://models.inference.ai.azure.com |
| AI_MODEL_API_KEY=\<key\>                                |
| AI_MODEL_NAME=                                          |


### Setup: Create an environment file

The environment file `setup.env` defines the environment variables described above. It may be created manually or using an interactive script included in the Docker image.

Use this command to run the script (remove `:<tag>` to use the `latest` image):

```bash
docker run --rm -it \
  --user $(id -u):$(id -g) \
  -v "$(pwd):/github/workspace"  \
  --entrypoint /makeenv.sh \
  eoepca/coding-best-practices-for-oss:<tag>
```

The `setup.env` file is created in the local folder using the current user and group IDs.

The script asks for the variables one by one, before generating the `setup.env` file.

For example:

```
=== Environment Variables Configuration Generator ===
Documentation: https://github.com/EOEPCA/coding-best-practices-for-oss-action/
Press ENTER to accept the [default] value.

Path to check (relative to /github/workspace) [.]: 
Report format (text|generic|sarif) [text]: 
Report file name [coding-best-practices-report.txt]: 
Default anchor file [coding-best-practices-issues.md]: 
Configuration file [examples/sample-config.yaml]: 

Do you want to execute rules selected by ID? (y/N): y
Comma-separated list of rule IDs (e.g. LNG002,DOC001) [DOC001,LNG001]: DOC001,DOC002

Do you want to enable verbose logging? (y/N):

Do you want to enable AI integration? (y/N): y

--- AI Model Configuration ---
AI model provider (free name) [Ollama]: 
AI model base URL [http://hostname:11434/v1]: 
AI model API key []: ollama
AI model name [llama3]: qwen2.5-coder:14B

✅ Environment configuration saved to 'setup.env'.
To use the variables in a container, add the '--env-file' parameter:
   docker run --env-file setup.env <OPTIONS> <IMAGE_NAME>
```

When the script is re-executed, it detects the presence of the `setup.env` file and proposes the values stored in it as default values.

Generated `setup.env` file:

```bash
# Generated Environment Variables
PATH_TO_CHECK=.
OUTPUT_FORMAT=text
OUTPUT_FILE=coding-best-practices-report.txt
DEFAULT_ANCHOR_FILE=coding-best-practices-issues.md
CONFIG_FILE=examples/sample-config.yaml
RULES=DOC001,DOC002
VERBOSE=false
AI_MODEL_ENABLED=true
AI_MODEL_PROVIDER=Ollama
AI_MODEL_BASE_URL=http://hostname:11434/v1
AI_MODEL_API_KEY=ollama
AI_MODEL_NAME=qwen2.5-coder:14B
```

### Execution

Execute the following command to analyse source code, replacing `<path-to-source-code>` as appropriate:

```bash
docker run --rm -it \
  --env-file setup.env \
  --user $(id -u):$(id -g) \
  -v "<path-to-source-code>:/github/workspace"  \
  coding-best-practices-for-oss:2026-10-19
```

### Example Execution

Output of the validation tool when applied to its own source code (`PATH_TO_CHECK=src`):

```
2026-10-19 17:02:25  INFO    Loaded configuration file: examples/sample-config.yaml
2026-10-19 17:02:26  INFO    Checking /github/workspace/src with 9 project rule(s) and 0 file rule(s)
2026-10-19 17:02:26  INFO    [DOC001] ❌ README (md, rst, txt) file missing in folder src
2026-10-19 17:02:26  INFO    [DOC004] ❌ Python CLI script must provide help: coding_best_practices_for_oss/__main__.py: Python script appears to be a CLI entry point but no --help support was detected (no argparse/click usage, and no manual '--help' handling found).
2026-10-19 17:02:26  INFO    [DOC004] ✅ Python CLI script provides help: coding_best_practices_for_oss/cli.py
2026-10-19 17:02:26  INFO    [DOC004] ✅ Python CLI script provides help: coding_best_practices_for_oss/rules/documentation/python_script_help.py
2026-10-19 17:02:26  INFO    [LNG002] Found 41 files; will scan them in chucks with --max-files=20
2026-10-19 17:02:39  INFO    [LNG001] ✅ No exotic languages used in src: JSON (popular), Python (popular)
2026-10-19 17:02:39  INFO    [LNG002] Found 41 files; will scan them in chucks with --max-files=20
2026-10-19 17:02:39  INFO    [LNG002] Detected 2 different languages used in 'src'
2026-10-19 17:02:39  INFO    [LNG002] ✅ Too Many Languages: Identified 2 different languages in 'src' (fine): JSON, Python
Keeping this 'print()' call for testing purpose
2026-10-19 17:02:39  INFO    [RES001] ❌ Found 11 print()/pprint() usage(s):
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:248:9 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:253:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:254:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:255:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:256:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:257:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:258:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:259:5 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:262:9 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/documentation/python_script_help.py:264:13 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES001] coding_best_practices_for_oss/rules/resilience/ban_print.py:38:13 [ruff T201] `print` found
2026-10-19 17:02:39  INFO    [RES002] ❌ Found 11 except blocks without logging
2026-10-19 17:02:39  INFO    [RES003] ❌ Found 2 mishandled exceptions:
2026-10-19 17:02:39  INFO    [RES003] coding_best_practices_for_oss/core/registry.py:27:16 [ruff BLE001] Do not catch blind exception: `Exception`
2026-10-19 17:02:39  INFO    [RES003] coding_best_practices_for_oss/core/registry.py:64:16 [ruff BLE001] Do not catch blind exception: `Exception`
2026-10-19 17:02:39  INFO    Done: 28 issue(s) found by 9 rule(s) on 34 file(s) in 13.55s
2026-10-19 17:02:39  INFO    Successfully saved: coding-best-practices-report.txt
```

Detailed information about each rule and each detected issue can be found in the generated report (by default: `coding-best-practices-report.txt`).
