# diverge-feedback

Findings from building two tools against **Diverge 1.0.5** as an outside consumer, on a self-hosted
install (daemon + provider + viewer, Ubuntu 26.04, one GPU host, podman 6.2.1).

The point of this repository is that every item is reproducible from a clean install, and the errors
are quoted verbatim. Nothing here is a feature request: each one is about a failure that does not say
what to do about it.

## Read this

**[REPORT.md](REPORT.md)** — five walls, with symptoms, verbatim errors, causes, what did *not* work,
and what did:

1. On an ext4 host **no container can start**, and the error names filesystem options rather than a fix.
2. `podman storage_path set` leaves a store that **crash-loops**, and the documented recovery
   (`storage_path delete`) cannot run — it refuses while mounted, and unmounting then deletes the
   directory *under* the mount, leaving the stale podman database intact.
3. `images read --info` reports a **reachable image** as unobtainable (it needs to be in the daemon's
   Store; `images push` with `"source":"daemon"` lands it).
4. `dependency-tools` exists **only when a program declares dependencies** — a listed tool is not a
   declared dependency, and nothing says so.
5. The Python-Agent **chunk contract fails opaquely**: `assistant_tool_call.arguments` must be JSON
   *text*, and an object fails the turn with `data did not match any variant of untagged enum
   AgenticLoopChunk`.

Plus a minor one about `sudo` resetting `PATH`, and a footnote on org package visibility that is
GitHub's behaviour rather than Diverge's.

## The two projects these came from

- **[local-llm-keyring](https://github.com/josephgarrigan/local-llm-keyring)** — a Diverge tool image
  holding the connection to one *local* OpenAI-compatible model server (Ollama, vLLM, llama.cpp,
  LM Studio, LiteLLM). Verified through Diverge against Ollama on a GPU: health check, model list, a
  real completion, the credential lifecycle, and an agent calling it. Its README separates what was
  observed from what was not.
- **[diverge-ledger](https://github.com/HAL-fm/diverge-ledger)** — a CloudEvents 1.0 provenance ledger
  over `events list` and tool logs, hash-chained and Ed25519-signed, verifiable offline. Exercised
  against a live daemon: 50 records, four edges agreeing with `diverge run events list`, six tool calls
  paired with their answers. It is a client, not a tool image.

## What is not being asked for

Neither repository needs a code review. The keyring is there to use if a local-model keyring is
useful; the ledger matters only if provenance is on the roadmap. If one thing from REPORT.md were
addressed, the highest-value one is item 1: catching the ext4 case at provider start, rather than
connecting, advertising `containers`, and failing per container.
