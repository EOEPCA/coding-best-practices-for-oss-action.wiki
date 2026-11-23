The validation tool may be integrated as an *Action* in a GitHub *Workflow*.

The file [`action.yml`](/EOEPCA/coding-best-practices-for-oss-action/blob/main/action.yml)) defines the inputs that may be used in the workflow definition.

The step used to execute the tool only needs to refer to the current repository and provide the necessary input values. No code must be included.

As can be seen in the example below, GitHub Action variables (`vars`) may be used to provide input values. It is however recommended to use GitHub `secrets` to provide sensitive values such as access keys and passwords.

Example workflow step:

```yaml
- name: Coding Best Practices for OSS
  uses: EOEPCA/coding-best-practices-for-oss-action@main
  with:
    path-to-check: '.'
    output-file: 'reports/coding-best-practices-report.json'
    output-format: 'generic'
    config-file: '.github/coding-best-practices.yaml'
    rules: ''              # empty: all the enabled rules
    verbose: 'false'
    ai-model-provider: '${{ vars.CBP4OSS_AI_MODEL_PROVIDER }}'
    ai-model-base-url: '${{ vars.CBP4OSS_AI_MODEL_BASE_URL }}'
    ai-model-api-key: '${{ secrets.CBP4OSS_AI_MODEL_API_KEY }}'
    ai-model-name: '${{ vars.CBP4OSS_AI_MODEL_NAME }}'
```

Using the above code, GitHub automatically builds the Docker image at runtime using the `Dockerfile` located in the repository `main` branch. It thus garantees to always use the latest stable version of the tool.