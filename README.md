# Connect Azure AI Foundry agents to Databricks Unity Gateway

Goal: an agent running on Azure AI Foundry (or Prisme AI) calls LLMs and MCP tools through your Databricks Unity Gateway.

## 1. What you build

```
 ┌───────────────────┐   Bearer token   ┌───────────────────┐
 │  Agent            │ ───────────────► │   Unity Gateway   │
 │  Foundry / Prisme │                  │  (your workspace) │
 └───────────────────┘                  └─────────┬─────────┘
                                                  │
                                       ┌──────────┴──────────┐
                                       ▼                     ▼
                                  ┌─────────┐           ┌─────────┐
                                  │   LLM   │           │   MCP   │
                                  └─────────┘           └─────────┘
```

The setup, in order:

```
 ┌───────────────────┐   ┌───────────────┐   ┌───────────────┐
 │ 1. Service        │   │ 2. Rights     │   │ 3. Token      │
 │    principal      │──►│    EXECUTE    │──►│    (1 hour)   │
 └───────────────────┘   └───────────────┘   └───────┬───────┘
                                                     │
 ┌───────────────────┐   ┌───────────────┐   ┌───────▼───────┐
 │ 6. Agent + MCP    │◄──│ 5. Foundry    │◄──│ 4. Test       │
 │    tool           │   │    connection │   │    with curl  │
 └───────────────────┘   └───────────────┘   └───────────────┘
```

- **There is no gateway endpoint to look up.** The gateway lives in your Databricks workspace. Its address is the workspace URL followed by `/ai-gateway`.
- **The agent only needs 3 things:** an address, a token, and the right to use the LLM or MCP it calls.

## 2. Your three endpoints

Replace `<workspace>` with your workspace URL, for example `adb-1234567890123456.7.azuredatabricks.net`.
Find it in the Azure portal, on the Azure Databricks resource, under **URL**.

| What | Address |
| --- | --- |
| Gateway root | `https://<workspace>/ai-gateway` |
| LLMs (OpenAI-compatible) | `https://<workspace>/ai-gateway/mlflow/v1` |
| An MCP | `https://<workspace>/ai-gateway/mcp-services/<catalog>.<schema>.<mcp_name>` |
| Token request | `https://<workspace>/oidc/v1/token` |

**Model name:** it goes in the `model` field of each request. Copy the exact name from Catalog Explorer: Catalog, `system`, `ai`, Models.
Example: `system.ai.databricks-gpt-5-4`.

## 3. Create the identity the agent uses

The agent should not use a person's account. Use a service principal (a technical account).

1. Create a service principal in your workspace: Settings, Identity and access, Service principals.
2. Open it, go to the **Secrets** tab, click **Generate secret**. Copy the **client ID** and the **secret** now, the secret is shown once.
3. Give it the right to call each LLM and each MCP:
   - In Catalog Explorer, open the model (or the MCP page in Unity Gateway), go to **Permissions**, click **Grant**.
   - Select the service principal and the `EXECUTE` privilege.
   - The principal also needs `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema.

CLI equivalent for a custom model service:

```bash
databricks grants update model_service main.default.my_model_service \
  --json '{"changes": [{"principal": "<service-principal-application-id>", "add": ["EXECUTE"]}]}'
```

## 4. Get a token

```bash
curl --request POST https://<workspace>/oidc/v1/token \
  --user "<client-id>:<client-secret>" \
  --data 'grant_type=client_credentials&scope=all-apis'
```

Response:

```json
{ "access_token": "eyJraWQiOi...", "token_type": "Bearer", "expires_in": 3600 }
```

- **The token lasts 1 hour.** Section 8 explains how to keep it fresh.
- **Every call sends it as** `Authorization: Bearer <access_token>`.

What happens on every call:

```
 Agent                    Token endpoint                 Unity Gateway                  LLM or MCP
   │                             │                             │                             │
   │ 1. client ID + secret       │                             │                             │
   │────────────────────────────►│                             │                             │
   │ 2. access_token (valid 1 h) │                             │                             │
   │◄────────────────────────────│                             │                             │
   │ 3. request + Bearer token   │                             │                             │
   │──────────────────────────────────────────────────────────►│                             │
   │                             │                             │ 4. EXECUTE granted?         │
   │                             │                             │ 5. forward the call         │
   │                             │                             │────────────────────────────►│
   │                             │                             │ 6. result                   │
   │                             │                             │◄────────────────────────────│
   │ 7. response                 │                             │                             │
   │◄──────────────────────────────────────────────────────────│                             │
```

## 5. Test the gateway before touching Foundry

Test an LLM:

```bash
export TOKEN=<access_token>

curl https://<workspace>/ai-gateway/mlflow/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "system.ai.databricks-gpt-5-4",
    "max_tokens": 100,
    "messages": [{"role": "user", "content": "Say hello in 3 words."}]
  }'
```

The same call with the OpenAI Python client:

```python
from openai import OpenAI

client = OpenAI(
    api_key="<access_token>",
    base_url="https://<workspace>/ai-gateway/mlflow/v1",
)

r = client.chat.completions.create(
    model="system.ai.databricks-gpt-5-4",
    messages=[{"role": "user", "content": "Say hello in 3 words."}],
    max_tokens=100,
)
print(r.choices[0].message.content)
```

Test an MCP (standard MCP "list tools" request):

```bash
curl https://<workspace>/ai-gateway/mcp-services/<catalog>.<schema>.<mcp_name> \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

If your MCP needs an `initialize` call first, test it from **AI Playground** instead: Tools, Add tool, MCP Servers.

## 6. Foundry: use the gateway as the agent's LLM

In the Foundry portal:

1. Open your project, **Connections**, **Add connection**, **Model**.
2. Choose **Supported endpoint**.
3. **Connection name:** `unity-gateway`.
4. **Base URL:** `https://<workspace>/ai-gateway/mlflow/v1`. Foundry adds `/chat/completions` itself.
5. **Authentication:**
   - **OAuth 2.0 (recommended):** client ID and secret from section 3, token URL `https://<workspace>/oidc/v1/token`, scope `all-apis`.
   - **API key (quick test):** header name `Authorization`, header value `Bearer {api_key}`, key = the token from section 4.
6. **Model configuration:** click **+ Add model**. In **Name**, enter the Databricks model name, for example `system.ai.databricks-gpt-5-4`.
7. Before saving, check that the generated **Request URL** ends with `/ai-gateway/mlflow/v1/chat/completions`.

Create the agent. The model reference is `<connection-name>/<model-name>`:

```python
import os
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition

project = AIProjectClient(
    endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

agent = project.agents.create_version(
    agent_name="gateway-agent",
    definition=PromptAgentDefinition(
        model="unity-gateway/system.ai.databricks-gpt-5-4",
        instructions="You are a helpful assistant.",
    ),
)

openai_client = project.get_openai_client()
conversation = openai_client.conversations.create()
response = openai_client.responses.create(
    conversation=conversation.id,
    input="What is Databricks?",
    extra_body={"agent_reference": {"name": agent.name, "type": "agent_reference"}},
)
print(response.output_text)
```

The request now goes: Foundry agent, Unity Gateway, LLM. You can see it in the model's **Metrics** tab in Catalog Explorer.

## 7. Foundry: give the agent an MCP from the gateway

1. In the Foundry project, create a connection of type **Custom keys**.
2. Key name: `Authorization`. Value: `Bearer <access_token>`.
3. Note the connection name, for example `unity-gateway-mcp`.
4. Add the MCP tool to the agent:

```python
from azure.ai.projects.models import MCPTool, PromptAgentDefinition

mcp = MCPTool(
    server_label="databricks_mcp",
    server_url="https://<workspace>/ai-gateway/mcp-services/<catalog>.<schema>.<mcp_name>",
    project_connection_id="unity-gateway-mcp",
)

agent = project.agents.create_version(
    agent_name="gateway-agent-mcp",
    definition=PromptAgentDefinition(
        model="unity-gateway/system.ai.databricks-gpt-5-4",
        instructions="Use the MCP tools to answer.",
        tools=[mcp],
    ),
)
```

## 8. Keep the token alive

The OAuth token lasts 1 hour. Pick one path.

```
                   ┌─────────────────────┐
                   │  Token (lasts 1 h)  │
                   └──────────┬──────────┘
          ┌───────────────────┴───────────────────┐
          ▼                   ▼                   ▼
 ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
 │ OAuth 2.0 in    │ │ Long-lived PAT  │ │ Scheduled job   │
 │ Foundry         │ │ (POC)           │ │ (production)    │
 │ LLM calls       │ │ LLM + MCP       │ │ MCP             │
 └─────────────────┘ └─────────────────┘ └─────────────────┘
```

| Path | When | How |
| --- | --- | --- |
| OAuth 2.0 in the Foundry model connection | LLM calls, production | Section 6, step 5. Foundry holds the client ID and secret and requests tokens. |
| Long-lived PAT of the service principal | POC, MCP | Create it once, paste it in the Foundry connection. |
| Scheduled refresh | MCP, production | A job calls the token URL (section 4) every 30 to 45 minutes and updates the Foundry connection. |

Create a long-lived PAT as the service principal (the lifetime below is 90 days):

```bash
databricks tokens create --lifetime-seconds 7776000 -p <service-principal-profile>
```

Notes:
- **PAT limits:** the default lifetime is the workspace maximum, and a token unused for 90 days is revoked.
- **PAT availability:** a workspace admin can disable PATs, so check this first.
- **Foundry cache:** a changed key-based connection can take about 2 minutes to reach the agent.

## 9. Prisme AI

Prisme AI uses the same three values: base URL `https://<workspace>/ai-gateway/mlflow/v1`, a Bearer token, and the model name.
Where to enter them depends on Prisme's own configuration screens, which are not covered by public documentation we could verify.

## 10. If it fails

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| 401 | Token expired or wrong | Request a new token (section 4). |
| 403 | The service principal lacks a right | Grant `EXECUTE` on the model or MCP, plus `USE CATALOG` and `USE SCHEMA`. |
| `model not found` in Foundry | Wrong model reference | Use `<connection-name>/<model-name>`, with the exact Databricks model name. |
| Connection "Inactive" in Foundry | Foundry cannot reach the workspace | Check IP access lists and Private Link on the workspace. The gateway must be reachable from the Foundry Agent Service. |
| 404 on the LLM call | Wrong base URL | Use `/ai-gateway/mlflow/v1`, not the bare workspace URL. |

## Sources

- Query models: https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/query-model-services
- Quickstart: https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/quickstart
- Register and call an MCP: https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/register-mcp-service
- MCP authentication: https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/authentication-networking
- OAuth M2M: https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m
- Personal access tokens: https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat
- Foundry, bring your own model gateway: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/ai-gateway
- Foundry, MCP tool: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/model-context-protocol
