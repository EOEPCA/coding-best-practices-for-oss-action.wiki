As described in the [Configuration page](Configuration), rules may rely on a service that runs a Large Language Model (LLM) to perform their validation.

To enable this, the tool must be given the service base URL, a (usually personal) access key, and the name of the model to execute (many services giving access to more than one model).

The service must be compatible with the [OpenAI API](https://developers.openai.com/api/reference/overview/) specification.

The configuration is provided using environment variables:

|        Name         |                             Description                             |              Default              |
| ------------------- | ------------------------------------------------------------------- | --------------------------------- |
| AI_MODEL_ENABLED    | Whether an external AI model (*OpenAI API compatible*) must be used | false                             |
| AI_MODEL_PROVIDER   | AI model provider name (free string)                                | -                                 |
| AI_MODEL_BASE_URL   | AI model service endpoint                                           | -                                 |
| AI_MODEL_API_KEY    | AI model API key (any string for Ollama)                            | -                                 |
| AI_MODEL_NAME       | AI model name                                                       | -                                 |

The `AI_MODEL_*` variables are only necessary if AI model integration is enabled (`AI_MODEL_ENABLED=true`).

If AI model integration is disabled, the rules that rely on the availability of an LLM are automatically disabled.

Example configuration for major AI model providers (replace the `<key>` with your personal API access key):

|               Anthropic / Claude               |
| ---------------------------------------------- |
| AI_MODEL_PROVIDER=Anthropic                    |
| AI_MODEL_BASE_URL=https://api.anthropic.com/v1 |
| AI_MODEL_API_KEY=\<key\>                       |
| AI_MODEL_NAME=claude-sonnet-4-6                |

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

|                            Cloudferro                           |
| --------------------------------------------------------------- |
| AI_MODEL_PROVIDER=Cloudferro                                    |
| AI_MODEL_BASE_URL=https://api-sherlock.cloudferro.com/openai/v1 |
| AI_MODEL_API_KEY=\<key\>                                |
| AI_MODEL_NAME=openai/gpt-oss-120b                               |
