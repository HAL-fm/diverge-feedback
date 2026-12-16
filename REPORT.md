# Diverge 1.0.5 — five walls an outside consumer hit

Written from a self-hosted install (Ubuntu 26.04, single NVMe, root ext4) running a daemon, a
provider, and a viewer, with two tool/agent projects built against `diverge-sdk` 1.0.5. Every item
below is reproduced from a real run; error strings are verbatim. Nothing here is a feature request.

Environment: Diverge 1.0.5 (daemon, provider, viewer, 2026-12-15 builds), podman 6.2.1, Ubuntu
26.04.1, kernel 7.0.0-48, no XFS anywhere on the host initially.

---

## 1. On an ext4 host no container can start, and the error names a filesystem option rather than a fix

**Symptom.** The provider starts, connects to the daemon, advertises `containers`, and every
container start fails.

**Error** (provider → podman, exit 125):

```
[graphdriver] prior storage driver overlay failed: storage option overlay.size and overlay.inodes
only supported for backingFS XFS. Found extfs
Error: configure storage: storage option overlay.size and overlay.inodes only supported for
backingFS XFS. Found extfs
```

**Cause.** Per-container `disk` is enforced with overlay `size`/`inodes`, which needs XFS with
project quotas. A default Ubuntu install puts `/` on ext4, so this is not an edge case — it is the
default path for the largest distribution we tried.

**Why it costs time.** The message mentions two filesystem options and no remedy. The actual
requirement — XFS mounted with `prjquota`, with the provider's podman storage pointed at it — has to
be inferred.

**Suggested.** Detect the backing filesystem at provider start and refuse with the remedy
("container disk limits need XFS with prjquota; see …"), rather than connecting, advertising
`containers`, and failing per container. Failing early and loudly would have saved the whole
sequence in item 2.

---

## 2. `podman storage_path set` leaves a store that crash-loops, and the documented recovery refuses to run

**Symptom.** After pointing podman's storage at a new XFS mount, the provider crash-loops
(`Restart=on-failure`, ~5s, indefinitely):

```
Error: the deployer could not be made: podman could not be asked: podman refused, exit status:
125: Error: database static dir "/home/<user>/.diverge/provider/podman_data/libpod" does not match
our static dir "/var/lib/diverge-podman/libpod": database configuration mismatch
```

**Cause.** `storage_path set` copies the data, but podman's `db.sql` records the **old absolute
static dir**; the copy then disagrees with the configured path. Confirmed: the moved `db.sql`
contained the old path and carried the move's mtime.

**What does not work.** `storage_path delete`, the obvious recovery:

- refuses while the target is a mount —
  `these are still mounted, and must be unmounted first: /var/lib/diverge-podman`;
- after unmounting, it deletes the *empty directory underneath the mount*; the XFS image is
  untouched, and the stale `db.sql` returns intact on remount. The provider then crash-loops exactly
  as before.

**What works.** Destroy the data itself, not the directory: unmount, `mkfs.xfs -f <image>`, remount,
start. (On a real partition the equivalent is wiping the store's contents.)

**Suggested.** Have `set` re-initialise podman's database at the destination, or write the store in a
form podman accepts at the new path. Failing that, make `delete` operate on the backing store instead
of refusing while mounted, and document the loopback-image case explicitly — that is the
recommended single-disk setup elsewhere in the docs.

---

## 3. `images read --info` reports a reachable image as unobtainable

**Symptom.** A public image whose manifest the provider fetches successfully still cannot be read.

**Right after** `images read --manifest <digest>` succeeded (returning the OCI manifest, with the
config digest matching the locally built image):

```
{"error":{"kind":"info","error":"the image could not be obtained to be read"}}
```

**Cause.** The provider can fetch the manifest from a listed registry while the *document* is not
obtainable from there; the image has to be in the daemon's Store.

**What works.** `images push` with `"platforms":["linux/amd64"]` and `"source":"daemon"`, which
lands it in the Store; the same read then returns the parsed document. (`"source":"client"` is
refused from the CLI, so a locally built image must go through a registry or another daemon.)

**Suggested.** Distinguish "held at a registry, not in the Store" from "cannot be obtained" in the
error, or land the image automatically on a read that would otherwise succeed.

---

## 4. `dependency-tools` appears only when the program declares dependencies, and nothing says so

**Observation.** An agent container whose record *lists* a tool (via `agents edit` on
`/tools/<id>`) has no `dependency-tools` binary, no environment variable naming a tool API, and no
discoverable tool endpoint:

```
$ diverge run agents exec ... --argv '["sh","-c","ls /usr/local/bin"]'
idle  idle3  pip  pip3  pydoc  python  python-agent  python3  …
$ diverge run agents exec ... --argv '["env"]'   # nothing matching diverge|proxy|api|tool|mcp
```

**Why it matters.** The documented keyring pattern — a tool holds the credential and hands it to an
agent's *program* through a daemon-attested API — reads as impossible from inside such a container.
We concluded the pattern could not work, and spent time designing around it, before realising the
binary arrives only once the program declares a dependency at `/register`.

**Suggested.** Document when `dependency-tools` is injected (and that a listed tool is not a
declared dependency), or ship it always with an answer that says no dependencies are declared.

---

## 5. The Python-Agent chunk contract fails opaquely on a plausible mistake

**Context.** `HARNESS.md` describes `assistant_tool_call` and leaves the arguments' type open to
inference; the SDK's `AssistantToolCallChunk` has `arguments: Option<String>` — JSON **text**, not an
object. Passing an object is the natural reading, and it fails the whole turn:

```
{"kind":"python","error":{"kind":"deserialize","path":"[0]","error":"data did not match any
variant of untagged enum AgenticLoopChunk"}}
```

**Cost.** One build-and-run cycle per guess: no field name, no position, no hint that a field's
*type* is the problem.

**Suggested.** Name the offending member and expected type in the refusal (the untagged enum is the
obstacle), or accept an object for `arguments` and stringify it.

---

## 6. Minor: "run it as root" meets a shell where the command is not on `PATH`

`storage_path` documents running as root. `sudo diverge …` answers:

```
sudo: 'diverge': command not found
```

because `sudo` resets `PATH` (`secure_path`). The working form is the absolute path with `--config`
placed before the subcommand:

```
sudo /home/<user>/.diverge/bin/diverge --config /home/<user>/.diverge provider podman storage_path set …
```

Worth showing in the docs in that form; it is easy to misread as "the CLI is broken".

---

## Footnote, not a Diverge defect

Making an org-owned container package public via the REST API returns `404 Not Found` even with
`admin:org`, while the package's settings page → Danger Zone → Change visibility works. That is
GitHub's behaviour, but since providers pull registries anonymously, a private package is unusable —
so a note in the publishing path would save others the detour.

## What we built against this

- `local-llm-keyring` — a Diverge tool image holding the connection to a local OpenAI-compatible
  server (Ollama/vLLM/llama.cpp/LM Studio/LiteLLM). Verified through Diverge against Ollama on a GPU:
  health check, model list, a real completion, and the credential lifecycle. 28 tests, CI green.
- `diverge-ledger` — a CloudEvents provenance ledger over `events list` and tool logs, hash-chained
  and Ed25519-signed, verifiable offline. Exercised against a live daemon: 50 records, four edges
  agreeing with `diverge run events list`, six tool calls paired with their answers.
