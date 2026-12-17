# Agent API Features

This document describes two features of the Agent API (`run_agent_sync`): **Guest Access** and **Structured Outputs**. It reflects Huf `v1.0.0-beta.12`.

## 1. Guest Access

### Purpose
To enable external applications or users without system accounts to interact with specific Agents. This is useful for public-facing chatbots or integrations.

### Configuration
1. Go to the **Agent** DocType.
2. Under the **Permissions** tab, check **Allow Public / Unauthenticated Access** (the `allow_guest` field).

Guest access is governed by this field alone: Allowed Users and Allowed Roles are never evaluated for unauthenticated callers.

### Usage
When enabled, Guest users can call `huf.ai.agent.integration.run_agent_sync` without logging in.

- **Endpoint:** `/api/method/huf.ai.agent.integration.run_agent_sync`
- **Method:** `POST`
- **Params:** `agent_name`, `prompt`, and optionally `conversation_id`, `external_id`, `channel_id`, `response_format`, `now`
- **Rate limit:** 20 calls per 60 seconds per caller (per IP for guests, per user for logged-in callers on Frappe v16)
- **Disabled agents** return a validation error, and a nonexistent agent and an agent with guest access off return the same "Agent not found or access denied." error to a guest.
- Guests cannot override the provider or model.

**Security Note:** Only enable this for Agents that are safe for public use. Anyone who can reach your site can run the agent and spend your LLM budget, so keep guest agents' tools minimal, and use the rate limit and run budgets.

**Queueing:** `run_agent_sync` is queue-first. Unless the call passes `now` or the agent has **Run immediately** enabled, it returns `queued: true` with an `agent_run_id`, and the result is read by polling `huf.ai.agent.integration.get_agent_run_status` (which also allows guests for guest-enabled agents).

---

## 2. Structured Outputs (JSON Mode)

### Purpose
To ensure the Agent returns data in a predictable, machine-readable JSON format, enabling reliable integration with other systems.

You can enforce a specific JSON structure for the Agent's response using the `response_format` parameter. This leverages LiteLLM's structured output capabilities (supports OpenAI, Gemini, etc.).

### Usage

Pass the `response_format` parameter to `run_agent_sync`. This parameter accepts a JSON Schema definition (or a dict equivalent).

#### Example (Python Request)

```python
import requests
import json

url = "https://your-site.com/api/method/huf.ai.agent.integration.run_agent_sync"

schema = {
  "type": "json_schema",
  "json_schema": {
    "name": "calendar_event",
    "strict": True,
    "schema": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "date": {"type": "string"},
        "participants": {"type": "array", "items": {"type": "string"}}
      },
      "required": ["name", "date", "participants"],
      "additionalProperties": False
    }
  }
}

payload = {
    "agent_name": "MySchedulerAgent",
    "prompt": "Schedule a meeting with Alice and Bob on Friday.",
    "response_format": json.dumps(schema), # Pass as string or JSON object
    "now": True # run inside the request so the reply carries the result
}

response = requests.post(url, json=payload)
print(response.json()["message"])  # Frappe wraps the result in "message"
```

### Supported Models
Ensure your selected Provider/Model supports structured outputs; support depends on the model and on LiteLLM. Check your provider's documentation.

### Response
When the run executes inside the request (`now`, or the agent has Run immediately), the result under `message` contains:
- `response`: The raw text returned by the model (a JSON string when a schema is enforced).
- `structured`: The parsed JSON object, or `null` when the output does not parse as JSON.
- `agent_run_id`, `conversation_id`, `session_id`, `tool_calls_made`.

A queued run returns `queued: true`, `status: "Queued"` and `response: null` instead.
