## AI Agents

Use AI Agents to give a model instructions and a defined set of actions it can
take through AI Tools. Run an agent from the admin interface, Bee, or PHP.

## Set up an agent

1. Install AI Agents, AI, and AI Tools. Configure your AI provider and select
   a model that supports tool calling for agents that use tools.
2. As a user with `administer ai agents`, open **AI Agents**
   (`admin/config/ai/ai-agents`) and select **Add agent**.
3. Enter a label and system prompt. Select the model and enable only the tools
   the agent needs. Use **Approval required** for tools that need a review.
4. Save, then open the **Explorer** at `admin/config/ai/ai-agents/explorer`.
   Choose the agent, enter a prompt, and review the response and run trace.

## Run from Bee or PHP

```sh
bee agent-list
bee agent-run AGENT_ID "Summarize this request"
```

Omit the message to start an interactive session. In PHP, call
`ai_agents_run($agent_id, $message, $options)`. A paused Bee run returns a
resume token. Pass it back with `--resume-token` and use `--approved=1` to
approve the pending tool call.

## Troubleshooting

- If a tool is missing, enable the module that provides it and check
  **Enabled tools** in the agent settings.
- If the model cannot run tools, check its capability in the AI settings and
  try a model that supports tool calling.
- If execution pauses for approval, review the pending action and resume the
  existing run.
