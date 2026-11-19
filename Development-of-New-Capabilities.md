
The structure of the repository is as follows:

```
/
├── action.yml                    # GitHub action properties
├── Dockerfile                    # for building a Docker image
├── entrypoint.sh                 # entry point of the Docker image
├── makeenv.sh                    # interactive script for generating a setup.env file
├── pyproject.toml
├── requirements.txt              # requirements file (actually declared in pyproject.toml)
├── LICENSE
├── README.md
├── src/
│   └── coding_best_practices_for_oss/
│       ├── __init__.py
│       ├── __main__.py           # entry point: python -m coding_best_practices_for_oss
│       ├── cli.py                # argument parsing, orchestration
│       ├── config.py             # read env.vars, load config file (yaml)
│       │
│       ├── core/
│       │   ├── __init__.py
│       │   ├── rule.py           # abstract base Rule class
│       │   ├── issue.py          # Issue/Finding dataclass (severity, message, location...)
│       │   ├── context.py        # RuleContext: file content, AST, metadata passed to each rule
│       │   ├── registry.py       # rule discovery/registration mechanism
│       │   ├── runner.py         # orchestrates: walk files -> run applicable rules -> collect issues
│       │   └── report.py         # generate reports (formats: text, generic (for SonarQube), sarif)
│       │
│       ├── rules/                # rules implementation, one sub-folder per category
│       │   ├── __init__.py
│       │   ├── documentation/
│       │   │   ├── __init__.py
│       │   │   ├── {rule-file}.py        # One file per rule
│       │   │   :
│       │   ├── security/
│       │   │   :
│       │   ├── maintainability/
│       │   │   :
│       │   ├── style/
│       │   :   :
│       │
│       └── utils/                # utility functions
│           ├── __init__.py
│           ├── file_tools.py     # recursive scan, skip-dirs, binary detection, shell script detection, ...
│           ├── log_tools.py      # logger initialisation
│           ├── ruff_tools.py     # execute specific ruff rules in subprocess
│           └── ai_tools.py       # query remote LLMs via OpenAI API endpoint
│
├── tests/
│   ├── conftest.py       # tests initialisation
│   ├── core/             # tests applying to the core modules
│   │   :
│   ├── rules/            # tests applying to the individual rules (also organised per category)
│   │   :
│   └── utils/            # tests applying to the utility modules
│       :
│
└── examples/
    └── sample-config.yaml   # sample configuration file
```

