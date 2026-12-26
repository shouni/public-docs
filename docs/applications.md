# Application and MCP Server Reference

The applications that combine the libraries in [libraries.md](libraries.md) and run on Cloud Run /
Cloud Tasks, and the MCP servers that are the entry point for AI agents.

It is here to look up **what each app keeps for itself and what it delegates to the libraries**.
Rules shared by every app are in the conventions ([URL naming](url-naming-convention.md),
[workers](worker-convention.md)) and are not repeated here. The overall design is in
"[The whole picture of a personal development ecosystem](https://zenn.dev/snknsk/articles/shouni-go-ecosystem-overview)"
(Japanese, like every article linked from this page).

---

## 🚀 Applications

### AP Story

A web application that generates "outline → script → design sheets → panels → pages" from a manuscript
(URL or text). The generation logic is delegated to `go-comic-kit`; this app narrows itself to **job
management, asynchronous execution, history and the API/MCP surface**.

* **Script gate**: the web form **stops at the script**. When the button is pressed the outline has not
  run, so the number of panels is unknown, and going straight to image generation could cost several
  times what was expected. Outline and script are text generation, orders of magnitude cheaper, so a
  person checks them there first.
* **One state document**: `comic_state.json` is the single source of truth; the history list, the detail
  page and regeneration all read and write it. Panel images live at **stable paths**
  (`panel_{panelID}.png`), which is what makes "redraw only panel 3 of 12" possible.
* **Deduplicating only what may be collapsed**: this app hit Cloud Tasks swallowing re-submissions as
  `ALREADY_EXISTS`; the rule it led to is in [task names](worker-convention.md#23-task-names-deduplication).

Why the script gate has two stages, and the holes around the state, are in
"[Don't start image generation before the panel count is known: designing an AI comic orchestrator](https://zenn.dev/snknsk/articles/79fa0d1bbb57e1)".

[GitHub - shouni/ap-story](https://github.com/shouni/ap-story)

---

### AP Voice

A web application that turns web articles or documents on GCS into narration with a chosen speaker and
style. Script generation is delegated to Gemini and synthesis to a VOICEVOX engine (through
`go-voicevox`); this app narrows itself to **job management, asynchronous execution, history and the
API/MCP surface**.

* **Script and audio are separate steps**: the job stops once the script exists and shows up in the
  history. To fix a reading or a speaker, **only synthesis is re-run, not generation**. Synthesis takes
  minutes, so running it on a script that is about to be fixed is wasted. It is the same decision as AP
  Story's script gate, but the reason to stop is rework, not cost.
* **The script is not in the task payload**: the synthesis task carries only the job ID
  ([large inputs](worker-convention.md#22-payload)). Scripts brought in by users take the same path, so
  there is one way to read a script.
* **The app owns the speaker vocabulary**: scripts name speakers in words (a character name plus a
  style such as "normal"), and `go-voicevox` resolves them to the engine's numeric IDs. The output
  schema given to the AI is built from the same speaker list, so **a speaker that does not exist never
  appears in a script**.
* **Readings are pinned where they can be**: proper nouns and coined words are unstable under
  morphological analysis. Per-spelling reading overrides (`audio`'s reading normalisation, used through
  `go-voicevox`) settle those first, and only the rest goes to the analyser.

[GitHub - shouni/ap-voice](https://github.com/shouni/ap-voice)

---

## 🔌 MCP Servers

Entry points for AI agents (Claude Code and others) to operate these tools and SaaS directly.

### AP MCP Slack

An MCP server that posts, updates and deletes messages and reads various information through Slack
Incoming Webhooks and the Slack Web API. It uses the stdio transport, launched as a command by the MCP
client, so there is no server to host.

* **Tools are registered according to credentials**: only the tools whose token or webhook is configured
  appear in the list. In a token-only environment the webhook tool is not registered at all.
* **Preview is the default**: every tool that changes Slack requires `confirm`; without it, it **does not
  touch Slack at all** and returns the payload that would be sent. There is no preview-only tool:
  with a second route, which route the model picks would decide whether the gate applies.

The MCP design that goes "beyond an API wrapper", confirm gate included, is in
"[Don't stop at an API wrapper: a Go design that makes Slack operations safe from an MCP server](https://zenn.dev/snknsk/articles/mcp-server-is-not-api-wrapper)".

[GitHub - shouni/ap-mcp-slack](https://github.com/shouni/ap-mcp-slack)
