# Changelog

## 0.2.0 (2026-11-30)

### Features

- `spark-router` can route to more than one named local server. A `servers` list in the settings file maps each model name to its own server, each with its own key. The single-server setup still works.
- A server marked `type: "openai"` is reached through a built-in translator: each request becomes an OpenAI Chat Completions call, and the answer — text, streaming and tool calls — becomes an Anthropic response. This lets a server that speaks the OpenAI API, such as LM Studio or Ollama, be used. A server marked `type: "anthropic"` (for example vLLM) is sent on unchanged, as before.
- `claude-agents --setup` asks for the label shown for the local model in Claude Code's `/model` menu, saved as `modelOptionName` (default "Local Agents").
- `claude-agents --setup` asks which software runs the AI server: vLLM (the Anthropic API), or LM Studio or Ollama (the OpenAI API). It keeps the other servers of the settings file and the other models of the first server. When another server already uses the model name, it asks again.
- `claude-agents --add-server` adds another AI server to the settings file, for example a second computer, or LM Studio or Ollama on this computer. It asks for a name, the address, the software, an API key and a model name, checks the server, and saves the key in a key file of its own.
- The health answer of the router lists the state of each server by name. A server of type `openai` is checked with `GET /v1/models`, because LM Studio and Ollama have no `/health` path.
- When a server of type `openai` sends an error record in a streamed answer, or its stream ends before the answer is complete, the router ends the stream with an Anthropic `error` event.
- `claude-agents --benchmark` measures only a first server that serves the Anthropic API (such as vLLM). For a first server of type `openai`, it stops with a message.

## 0.1.0 (2026-10-26)

### Features

- `claude-agents` starts Claude Code with your local model in the `/model` menu as "Local Agents", next to the Claude models.
- `spark-router` sends each request to your local model server or to Anthropic, by the model name in the request.
- `--all-local` sends every request, from the main session and from agents, to your local model.
- In `--all-local` sessions, a Stop hook sends the model back once when a reply says what the model will do next but makes no tool call. `claude-agents --missed-tool-calls` counts these events.
- An example settings file, `examples/settings/all-local-guarded.json`, turns on Claude Code's sandbox, blocks reads of common secret files and turns off WebFetch. See `docs/local-model-safety.md`.
- Requests to the AI server do not carry your Claude login. The router adds the AI server key, and changes the reasoning effort "max" and "xhigh" to "high".
- When a session ends, the launcher puts back the default model that `/model` saved for all sessions, so plain `claude` keeps working.
- The router accepts only requests addressed to `127.0.0.1` or `localhost`, and it routes only JSON requests.
- `claude-agents --setup` asks for the AI server's address, API key and model name, saves them, and checks that the AI server answers.
- `claude-agents --benchmark` measures the speed of your AI server: the time to the first token and tokens per second.
- The launcher command is `claude-agents`. The npm package is still `local-agents-cc`.
