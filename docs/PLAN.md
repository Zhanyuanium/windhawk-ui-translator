# Implementation plan

Status: P0, P1, P2, P4 and P5 complete; P3 is dropped (Google provider not
implemented or planned); P6 optional. This document is the agreed scope —
update it when decisions change.

## Problem

Windhawk 2.0's UI text is localized (`zh-CN` included), but mod-authored
content is not. Mod names and summaries only have the `@name:zh-CN` /
`$description:zh-CN` / `$options:zh-CN` metadata channel; READMEs and
changelogs have none — every mod is read in English.

## Target

Windhawk 2.0.0-alpha.8. Its UI is `windhawk-ui.exe`: a Tauri 3 (alpha) shell
around WebView2, with a React 19 + antd 6 front end compiled into the exe
(brotli). `windhawk.exe` is only the tray/launcher and hosts no webview.

## Verified facts the design depends on

| Fact | How it was established |
| --- | --- |
| UI process is `windhawk-ui.exe`; `windhawk.dll` (mod host) is already loaded there | local process tree + module list |
| Tauri links `WebView2LoaderStatic.lib`, so `CreateCoreWebView2EnvironmentWithOptions` is neither import nor export | PE import/export dump of the installed binaries |
| `EmbeddedBrowserWebView.dll` exports `CreateWebViewEnvironmentWithOptionsInternal` and the static loader resolves it with `GetProcAddress` | `objdump -p` on the installed WebView2 runtime |
| Page CSP is `default-src 'none'; connect-src 'self' ipc: http://ipc.localhost https://mods.windhawk.net …` | installed `tauri.conf.json` |
| Page origin is `http://tauri.localhost`; all host data arrives through `window.postMessage` envelopes `{type, command, data, messageId}` | front-end sources `tauriApi.ts` / `webviewIPC.ts` |
| Mod content surface: `[data-testid="mod-details"]`, `.windhawk-row-meta-title`, `.windhawk-row-meta-description`, `.ant-card-meta-title`, `.ant-card-meta-description`, `.ant-typography`, `[data-testid="installed-mods-table"]`, `[data-testid="mod-setting-description-text"]`, `.ant-select-item-option-content` | front-end sources |

## Architecture

```
windhawk-ui.exe (Tauri/wry)
  2.0.0-beta.1+ (preferred):
    WhUiExtensionRegister(engine.js, handler) -> windhawkExtension port in page
    dedicated dispatch thread (HWND_MESSAGE) handles messages, replies & settings
  older builds (fallback):
    GetProcAddress("CreateWebViewEnvironmentWithOptionsInternal") <- hooked
      +- wrap the environment-completed handler
           +- environment vtable [3] / [21] wrapped (controller creation)
                +- controller-completed handler -> get_CoreWebView2
                     +- AddScriptToExecuteOnDocumentCreated(engine.js)
                     +- add_WebMessageReceived(bridge)
  settings (Wh_GetStringSetting) + Wh_ModSettingsChanged
  worker threads: WinHTTP requests; results marshalled back with PostMessage
  saver thread: debounced cache persistence (the dispatch thread never serializes it)
```

* The page cannot reach translation APIs — its CSP `connect-src` blocks them —
  so the mod makes every HTTP request (WinHTTP) on the page's behalf and the
  API key never reaches JavaScript.
* The C++/JS protocol is plain-text framing: `\x1f`-separated fields over
  `PostWebMessageAsString` / `TryGetWebMessageAsString`. The mod parses no
  JSON; request bodies, prompts and response parsing all live in JavaScript.
* Fail-soft everywhere: a hook that does not match the expected shape logs and
  does nothing. Safe mode and `windhawk-cli mod disable` are the recovery
  paths.

## Interaction

* There is no display-mode switch: the page always shows the translation in
  place (the earlier replace/bilingual selector was dropped). The original is
  one hover or tap away.
* Desktop: hover a translated block to see the original; moving away restores
  the translation.
* Touch: a tap shows the block's original, a second tap restores it. A
  two-finger double-tap toggles translation itself, like `shortcutToggle`;
  `gestureToggle` disables the gesture.
* Covered surfaces, each with its own switch (`scopeReadme`, `scopeSettings`,
  `scopeModName`, `scopeModSummary`, `scopeChangelog`): README and changelogs
  on the details page; setting titles, descriptions, tooltips, dropdown
  values/options and reset labels on the settings page; mod names and one-line
  summaries in the tile grid, the table view and the details header. The
  Source tab (CodeMirror virtualized view) and Windhawk's own interface
  strings are not translated.
* Implementation, chosen so React re-renders cannot throw:
  * prose blocks (README/changelog markdown) get `data-wh-orig="1"` plus a
    hidden CSS rule, and a translated clone replaces them; React keeps its own
    nodes;
  * compact/interactive hosts (setting titles, descriptions, options, mod
    names and summaries) swap text-node values, keeping every node in the DOM;
  * a `MutationObserver` re-applies both after React reconciles.
* No floating button. Errors go to `Wh_Log`. In-app notification is not
  implemented: it would fabricate an IPC reply and corrupt request
  correlation.

## Translation engine (JavaScript)

* Scanning is restricted to known content containers, with a generic fallback
  for English block hosts and a deny list (code, editors, our own nodes, URLs,
  identifiers, versions, numbers, text that already contains CJK when the
  target language is itself CJK, the details header's metadata row, and
  Windhawk's own Settings page).
* Inline markup is protected by the placeholder scheme ported from
  kiss-translator.
* Batching: ≤20 segments / ≤10000 chars / 400 ms window, concurrency 4–6,
  retry 2× with backoff on 429/5xx.
* Default target language follows Windhawk's own language setting
  (`HKLM\SOFTWARE\Windhawk\Settings\Language`, read by the mod), then
  `document.documentElement.lang`, then `navigator.language` (the Windows
  display language). Portable builds have no registry value and fall back to
  the page/OS language.
* Cache: the mod owns the store, not the page (the page's origin storage is
  not used). An in-memory map under `Wh_GetModStoragePath()` is persisted by a
  single saver thread with a 2 s debounce; entries expire after
  `cacheTtlDays` and the store is capped at 8 MB, oldest entries evicted first
  only while over the cap. The key includes provider and model (v4 prefix),
  the target language and a text hash; any non-empty key and value is accepted,
  so an LLM→Edge fallback result can be stored.

## Providers

The `provider` setting resolves as follows:

* `edge` — Microsoft's free endpoint; never the LLM.
* `google` — not implemented and not planned. The value is still accepted by
  the setting for compatibility; it resolves to Edge with one log line.
* `llm` — the OpenAI-compatible endpoint. A missing key does not switch
  providers: the request goes out without `Authorization` and the endpoint
  decides.
* `auto` — the LLM only when a key is configured and `llmBaseUrl` is set
  (`llmModel` is optional: the endpoint's default applies); otherwise Edge.
  "A key is configured" means
  `llmKeySource` is `credential` (a credential was actually read) or `setting`
  (the plaintext field is non-empty). A missing credential with an empty
  plaintext field reports `none`, so `auto` stays on Edge.

### LLM request shape

One chat-completions request per batch:

```
POST <llmBaseUrl>/chat/completions
Content-Type: application/json
Authorization: Bearer <key>        <- added by the mod, never by the page

{"model": "<llmModel>", "temperature": 0, "messages": [
  {"role": "system", "content": "<prompt>"},
  {"role": "user", "content": "{\"targetLanguage\":\"<tag>\",\"segments\":[{\"id\":1,\"text\":\"...\"}],\"glossary\":{\"source\":\"target\"}}"}
]}
```

* The user message is the batch as a JSON string; `glossary` is present only
  when the setting has entries.
* The prompt asks for one raw JSON object
  `{"translations":[{"id": 1, "text": "..."}]}`; ids are 1-based positions in
  `segments`. The reply may be fenced or wrapped in prose, so the page takes
  the first `{` through the last `}`.
* At most 12 segments / 6000 characters per request, one retry on
  timeout/429/5xx; a failed LLM session falls back to Edge until the page
  reloads.

## Secrets

The LLM key is read in C++ from Windows Credential Manager (`CredReadW`,
generic credential target named in the settings) with a plaintext setting as
fallback. Write it with
`cmdkey /generic:<target> /user:translator /pass:<key>`; the mod reads it at
start and on every settings change. A missing credential logs one line with
the target name and Win32 error, then falls back to the plaintext setting;
`llmKeySource` reports `credential`, `setting` or `none` accordingly.
`Authorization` is added only for requests whose host equals `llmBaseUrl`'s
host (case-insensitive; port and path ignored, so
`<llmBaseUrl>/chat/completions` matches), never for `edge.microsoft.com` or
`translate.googleapis.com`. The key is never logged and never sent to the
page.

## Phases

| Phase | Scope | Done when |
| --- | --- | --- |
| P0 ✅ | hook chain, script injection, message bridge, logging | log shows hook + injection + `p0:ack` round trip |
| P1 ✅ | bridge, settings, one provider (Edge) | hovering a block on the details page yields Chinese |
| P2 ✅ | scanner coverage (README, settings, mod names, summaries, changelog) and the OpenAI-compatible LLM provider: chat completions, glossary, credential-backed key injection | all five surfaces covered, code blocks untouched; LLM translations work with a configured key |
| P3 ❌ | Google provider | dropped; `google` resolves to Edge with one log line |
| P4 ✅ | interaction: in-place swap, hover-revert, tap toggle, two-finger double tap, shortcut | implemented; no React errors seen when switching tabs or mods |
| P5 ✅ | unload safety, long documents, docs, screenshots, release checklist | safe mode recovers; docs complete |
| P6 (optional) | source-tab comments (CodeMirror decorations) | — |

## Development loop

`scripts/dev.ps1` is the only script: `install` (administrator; compiles with
`windhawk-cli mod install --file` and does not restart), `restart` and `log`
(no elevation). `install -AppRoot <dir>` compiles into a portable app
root instead of the real installation. README.md has the command table.

## Risks

1. `CreateWebViewEnvironmentWithOptionsInternal` is a private export; an
   Evergreen WebView2 update can change it. Mitigation: validate the module
   and vtable slot addresses at runtime, log the WebView2 version, fail soft.
2. A crash in `windhawk-ui.exe` locks the user out of the UI that disables the
   mod. Mitigation: safe mode, CLI disable, fail-soft defaults.
3. COM lifetime/threading mistakes. Mitigation: all WebView2 calls on the UI
   thread, strict reference counting, a single `Init → Running → Stopping →
   Stopped` lifecycle, and a teardown that waits for every callback object
   handed to WebView2 to reach its final Release.
4. React reconciliation undoing the swap. Mitigation: never move React nodes;
   re-apply from a MutationObserver.
5. Privacy: page text leaves the machine. Mitigation: README disclosure,
   per-surface toggles, no telemetry.

## Unload policy

Unload happens only after every callback path into this image has stopped.

In UI extension mode (Windhawk 2.0.0-beta.1+), `Wh_ModBeforeUninit` stops the
HTTP workers and cache saver (`INFINITE` joins), calls `WhUiExtensionUnregister`
(which raises `close` in the page to restore the DOM and blocks until any
running message handler returns), drains and destroys the dispatch window on
the dedicated pump thread, and joins that pump thread with `INFINITE`.

In the legacy WebView2 hook mode, unload happens only after WebView2 has
released everything it was given.

`Wh_ModBeforeUninit` runs on Windhawk's engine thread. It stops the HTTP
workers and the cache saver (both joined with `INFINITE`), posts a teardown
request to the message-only window on the WebView2 UI thread, and waits on an
event. On the UI thread the handler tells the page to restore its text,
removes the document-created script and event handlers, restores the
environment vtable and releases the webview reference. The event is signalled
once cleanup completes and both counters — wrappers handed to WebView2 and
held `AddScript` references — reach zero; the decrement may happen on any
thread. The UI thread keeps running Tauri's message loop while the engine
thread waits, so completions arrive without a nested pump.
A final blocking `SendMessageW` destroys the dispatch window and unregisters
its class; it returns after the UI thread came back through its own message
loop, and the module's entry points never pump messages, so it cannot be
inside one when that happens.

Failures come in two classes. A failed cleanup step — a worker or cache saver
join, the window destroy, the class unregister — blocks the unload rather than
letting the image go while its code may still be reachable. A wrapper released
on a non-UI thread is different: the counters show the tracked references were
released, but not that the function running the last `Release` has returned,
and waiting forever would block Windhawk's engine thread. After the wait the
mod therefore sleeps out a 2 s grace from that last off-thread release, then
continues with a `DEFECT` log. This is an accepted residual race: a thread
paused longer than the window could still resume into unmapped code. The wait
before the grace has no deadline, so a completion that never fires, a stalled
worker or UI thread, or a failed cleanup step still leaves the unload waiting.

There is no self-pin: the mod never takes a loader reference to stay resident.

