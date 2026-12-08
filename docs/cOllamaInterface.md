# Ollama (local LLM) provider

`cOllamaInterface` uses Ollama's **OpenAI-compatible Chat Completions API**, reusing DTAI's `cChatGPTRequest`, `cChatGPTTranslator`, and conversation/tool-call implementation.

## Set up

1. Install and start Ollama on the same Windows machine as the DataFlex application (or configure network access explicitly).
2. Download a model, e.g. `ollama pull llama3.2`.
3. Add `Use ollamaai.pkg` to the DataFlex application, or select **Ollama** in the AIDemo, AIChatExample, AI Dialogue Demo or AI Tool Call Test view.
4. Select the model from `ModelList`, or set `psModelId` explicitly.

```dataflex
Use ollamaai.pkg

Set psModelId of ghoOllamaAI to "llama3.2"
// Optional: remote Ollama server instead of local instance
// Set psHost of ghoOllamaAI to "192.168.1.100"
// Set piRemotePort of ghoOllamaAI to 11434

Get CreateRequest of ghoOllamaAI "Say hello." to hoRequest
Get MakeRequest of ghoOllamaAI hoRequest to Response
Send Destroy of hoRequest
```

The defaults are **HTTP** (not HTTPS), host `localhost`, port `11434`, model `llama3.2`, and `piMaxTokens=2048`. Set `psHost` to a hostname/IP address **without** `http://`, a port, or the `/v1` suffix: DTAI's HTTP transfer class constructs the URL from `psHost`, `piRemotePort`, and the `v1/...` path. The effective API URL is `http://localhost:11434/v1/chat/completions`; model listing calls `http://localhost:11434/v1/models`.

No API key or environment variable is needed. The provider does not send an Authorization header.

## Capabilities and caveats

- Supports single-turn requests (`CreateRequest`/`MakeRequest`) and conversation/tool requests (`Chat`/`BuildConversationRequest`).
- Available local models are read from `/v1/models`; use `ollama pull MODEL` first.
- Sends the OpenAI-compatible `max_tokens` member, **not** `max_completion_tokens` or `reasoning_effort`.
- Supports image attachments only when the installed Ollama model supports images. PDF/file parts are disabled; extract PDF text before including it.
- Tool calling depends on the chosen Ollama model supporting tools; not all local models do.
- Responses are non-streaming; local inference can be slow. Set the HTTP receive timeout as needed (for example, `Send SetTimeout of ghoOllamaAI 120`).
- Do not expose an unprotected Ollama service to the public internet; use an authenticated/protected proxy for remote access.

Compile `DTAILibCompileCheck.src` and run `DTAIOfflineTests.src` in the DataFlex Studio. The offline tests do not require Ollama to be running; live requests must be tested on your machine.
