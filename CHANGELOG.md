# Changelog

## 0.1.1 - 2026-12-18

- Fix: the `vision.md` prompt override is now read from pi's agent dir, so it
  follows `PI_CODING_AGENT_DIR` and `--agent-dir` instead of always `~/.pi/agent`.
- Add: vision calls are recorded with `pi.appendUsage({ kind: "vision" })` (pi >= 1.8.0),
  so their tokens show in the footer, `/session` and stats. Cost is 0 (server price unknown).
- CI: tests run on GitHub Actions (Ubuntu, Node 22 and 24; macOS informative only).

## 0.1.0 - 2026-11-06

- Add: `VISION_FORCE=1` routes images through the vision model even when the active
  model is declared image-capable (e.g. `deepseek-flash`), to keep images local.
- Fix: startup check and `/vision` now send `VISION_API_KEY` to `/models`, so
  servers requiring a key (OpenAI, OpenRouter) no longer report "unreachable: HTTP 401".
- Fix: an invalid or empty `VISION_TIMEOUT_MS` now falls back to 120000 ms instead
  of failing every vision call.
- Fix: multiple pasted images are now described one after another, so each call
  gets its own timeout and single-request local servers no longer time out.
- Refactor: startup check and `/vision` share a single `listModels()` helper.
- Fix: Ollama models listed as `name:latest` now match `VISION_MODEL=name`
  (no more false "model not found" warning).
- Tests: `npm test` covers model-name matching and config parsing.
- Docs: README section on running pi in Docker (env vars via `DOCKER_ARGS`, `host.docker.internal`).
- Docs: removed outdated install path from the extension header comment.
- Docs: fixed the 0.0.1 release date in this changelog (2026, not 2025).

## 0.0.1 - 2026-08-04

Initial release.

- Intercepts pasted images and `read` calls on image files, routes them to any
  OpenAI-compatible vision server (llama.cpp, Ollama, vLLM, LM Studio, OpenRouter).
- Config via env vars: `VISION_BASE_URL`, `VISION_MODEL`, `VISION_API_KEY`, `VISION_TIMEOUT_MS`.
- Startup health check: notifies when vision is not functional (missing config,
  unreachable server, model not found).
- `/vision` command: validate server URL/port and list available models.
- Editable vision prompt (`agents/vision.md`) with user override support.
- No-op when the active model already supports images.
