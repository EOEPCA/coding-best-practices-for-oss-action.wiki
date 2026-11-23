The tool is available as a pre-built Docker image with all its internal dependencies installed.

Refer to [Docker Hub](https://hub.docker.com/r/eoepca/coding-best-practices-for-oss) for the latest available version (tagged with either a date or a version number).

The tool uses environment variables for its high-level configuration, and a configuration file for a refined control of the rules to be applied.

The environment variables (*Run parameters*) are described in the [Configuration page](Configuration).

Setting `AI_MODEL_*` variables is necessary for applying validation rules that rely on an external LLM service.

Configuration examples are provided in the [Large Language Model (LLM) page](Using-an-LLM).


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
