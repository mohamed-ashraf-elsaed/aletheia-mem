> Machine-translated from the English README on 2026-10-26. Review welcome: open a pull request against this file.
> Source: [README.md](../../README.md) · source-sha256: 63f99017dfa559d58e34e7cb9947daaeb9f84dd946a3cb55a70fa0a4a3376bbe

[English](../../README.md) · [中文](README.zh.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-br.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [한국어](README.ko.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Русский](README.ru.md)

<p align="center"><img src="../assets/logo.png" alt="Aletheia" width="320"></p>

# Aletheia

**Ein kostenloser, lokaler Hub für Gedächtnis und Regeln für KI-Programmierwerkzeuge.**<br>Dauerhaftes Gedächtnis für Claude Code, Codex CLI, Cursor, Gemini CLI, Windsurf und OpenCode: eine lokale, werkzeugneutrale Alternative zu claude-mem.

[![Licence](https://img.shields.io/github/license/mohamed-ashraf-elsaed/aletheia-mem)](../../LICENSE)
[![Tests](https://github.com/mohamed-ashraf-elsaed/aletheia-mem/actions/workflows/test.yml/badge.svg)](https://github.com/mohamed-ashraf-elsaed/aletheia-mem/actions/workflows/test.yml)
[![Last commit](https://img.shields.io/github/last-commit/mohamed-ashraf-elsaed/aletheia-mem)](https://github.com/mohamed-ashraf-elsaed/aletheia-mem/commits/main)
[![Stars](https://img.shields.io/github/stars/mohamed-ashraf-elsaed/aletheia-mem)](https://github.com/mohamed-ashraf-elsaed/aletheia-mem/stargazers)
[![Open issues](https://img.shields.io/github/issues/mohamed-ashraf-elsaed/aletheia-mem)](https://github.com/mohamed-ashraf-elsaed/aletheia-mem/issues)
![Status](https://img.shields.io/badge/status-alpha-orange)
![Bun](https://img.shields.io/badge/bun-%3E%3D1.1-black)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20Windows%20%28CI%20tested%29-lightgrey)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mohamed-ashraf-elsaed-aletheia-mem-bbfe4348/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mohamed-ashraf-elsaed-aletheia-mem-bbfe4348)

Gelistet in der [offiziellen MCP-Registry](https://registry.modelcontextprotocol.io/v0/servers?search=aletheia-mem), bei [Glama](https://glama.ai/mcp/servers/mohamed-ashraf-elsaed/aletheia-mem), [mcpservers.org](https://mcpservers.org/servers/mohamed-ashraf-elsaed/aletheia-mem), [TensorBlock awesome-mcp-servers](https://github.com/TensorBlock/awesome-mcp-servers/pull/4715) und [AlternativeTo](https://alternativeto.net/software/aletheia-mem/).

**Status: Alpha.** Die Gedächtnis-Engine und die Installer funktionieren in Tests. Die echten Claude Code, Command Code, Codex CLI und OpenCode haben die erzeugte MCP-Konfiguration aufgelistet. Hooks liefen in realen Sitzungen von Claude Code (zwei Tage Nutzung), Command Code (eine kurze Sitzung) und Codex CLI (eine interaktive Sitzung), alle auf dem Rechner des Autors und einem Nutzer, mit redigierten Geheimnissen und ohne vom Prüfer gefundene Lecks. In Cursor, Gemini CLI, Windsurf oder OpenCode wurde noch kein Hook ausgeführt, und die Antwortgenauigkeit ist nicht gemessen. Die CI führt die Testsuite unter Linux, macOS und Windows aus. Unter Windows werden zwei Hook-Prüfungen (Windsurf und Gemini CLI) übersprungen und kein echtes Tool wurde dort ausprobiert; Windows ist daher nur in der CI getestet.

Maschinelle Übersetzungen liegen in `docs/i18n/`; das englische Original ist maßgeblich. Keine Übersetzung wurde von einem Muttersprachler geprüft.

## Was es ist

Aletheia ist ein kostenloser, lokaler Hub für Gedächtnis und Regeln für KI-Programmierwerkzeuge. Jedes Werkzeug liest denselben SQLite-Speicher über MCP, REST oder die CLI, und deine Regeln werden in die eigene Anweisungsdatei jedes Werkzeugs geschrieben. Es soll Claude Code, Codex CLI, Cursor, Gemini CLI, Windsurf und OpenCode ein gemeinsames, dauerhaftes Gedächtnis geben; die folgenden Abschnitte sagen, welche davon auf einer echten Installation geprüft wurden.

Jeder Programmieragent vergisst zwischen Sitzungen, und jeder erinnert sich anders. Aletheia speichert Gedächtnis und Regeln einmal auf deiner Maschine und lässt jedes Werkzeug sie in dem Format lesen, das es bereits versteht. Es gibt kein Konto, keine Telemetrie und keinen Netzwerkaufruf, außer du konfigurierst einen Modellanbieter. Es lauscht nur auf Loopback.

## Installation in drei Befehlen

```bash
git clone https://github.com/mohamed-ashraf-elsaed/aletheia-mem
cd aletheia-mem
bun bin/aletheia-server.mjs
```

Öffne <http://127.0.0.1:37790>. Benötigt [Bun](https://bun.sh) 1.1 oder neuer. Es gibt keinen Schritt `npm install`, weil es keine Laufzeitabhängigkeiten gibt.

Der erste Bildschirm hat fünf Tabs: **Home** (hier beginnen: ein Projekt wählen und in einfachen Worten sehen, was Aletheia darüber weiß, welche Regeln gelten und welche Werkzeuge verbunden sind), **Activity** (Aletheias eigene Ansicht der Anfragen und Sitzungen, an denen deine Werkzeuge gearbeitet haben), **Knowledge** (suchen, bearbeiten, anheften, ausblenden, exportieren), **Rules** (einmal schreiben und synchronisieren) und **Connections** (Installer-Status und Audit).

## Wie die Erfassung funktioniert

```bash
aletheia install claude-code --write
aletheia install cursor --write
aletheia install --list          # capability level and verification per tool
```

Ohne `--write` ist der Befehl ein Probelauf. Er zeigt jede Datei, die er ändern würde, und schreibt nichts. Jede geänderte Datei erhält eine Sicherung mit Zeitstempel. Hooks rufen den installierten Befehl `aletheia` auf, entfernen Geheimnisse und `<private>`-Blöcke vor dem Speichern, legen bei nicht verfügbarer Datenbank eine Warteschlange auf der Festplatte an und beenden sich immer mit 0, damit sie den Host nie blockieren. Die Komprimierung wird eingereiht, nicht im Hook ausgeführt. Details und die genaue Hook-Liste je Host: [docs/25](../../docs/25-installers.md).

## Mit welchen Werkzeugen es sich verbindet

Aletheia hängt nicht von einem einzigen Werkzeug ab. Es spricht MCP (stdio und HTTP), eine einfache REST-API und eine CLI und schreibt die Anweisungsdatei, die jedes Werkzeug bereits liest. Was geprüft wurde und was nicht:

| Check | Result |
|---|---|
| MCP server against the official MCP SDK client | Passes (protocol versions 2025-11-25 to 2024-11-05) |
| Config formats for Claude Code, Command Code, Cursor, Codex CLI, Gemini CLI, Windsurf, OpenCode | Written from official docs fetched 2026-10-26 and tested against fixtures. **Not tested on a real install.** |
| Claude Desktop MCP config | Documented and merge-tested against a fixture; not opened in the app |
| Rules files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules/*.mdc`, `.windsurf/rules/*.md`, Copilot, Aider | Written and tested in temp folders (`docs/verification/rules-targets.md`) |
| Any of the above **on a real install of that tool** | **Not tested yet.** Reports welcome. |
| Automatic capture through a tool's hooks | Built for Claude Code, Command Code, Cursor, Codex CLI, Gemini CLI and Windsurf. Each installed hook command is exercised end to end in a temp HOME with a recorded payload; none has been run inside the tool. OpenCode is MCP+rules. |

<!-- gen:tools -->
| Tool | Capture | Context | Verification | Hook events installed |
|---|---|---|---|---|
| claude-code | yes | yes | MCP connection 2.1.312 on 2026-10-27; hooks ran in real sessions over two days of use; PreToolUse (read gate, off by default), PostToolUseFailure and SubagentStop have run in tests only; one user on one machine | SessionStart, UserPromptSubmit, PreToolUse (tests only), PostToolUse, PostToolUseFailure (tests only), Stop, SubagentStop (tests only), SessionEnd |
| command-code | yes | yes | MCP connection 1.88.1 on 2026-10-27; hooks ran in one short session; one user on one machine | SessionStart, PostToolUse, Stop |
| cursor | yes | yes | config written from docs, not tested on a real install | sessionStart, beforeSubmitPrompt, postToolUse, afterAgentResponse, stop, sessionEnd |
| codex | yes | yes | MCP connection 0.165.0 on 2026-10-29; hooks ran in one interactive session (reviewed once with /hooks); one user on one machine | SessionStart, UserPromptSubmit, PostToolUse, Stop, SessionEnd |
| gemini-cli | yes | yes | config written from docs, not tested on a real install | SessionStart, BeforeAgent, AfterTool, AfterAgent, SessionEnd |
| windsurf | yes | no | config written from docs, not tested on a real install | pre_user_prompt, post_run_command, post_write_code, post_cascade_response |
| opencode | no | no | MCP connection 1.18.33 on 2026-10-27; hooks not run | none (MCP and rules only) |

_Generated from src/hub/install.mjs via `aletheia install --list`. Capture means a hook event records activity; context means a hook injects memory at session start. A row says MCP connection when the real CLI listed the server. Hooks have run in real sessions of Claude Code (two days of use), Command Code (one short session) and Codex CLI (one interactive session), one user on one machine; Cursor, Gemini CLI, Windsurf and OpenCode hooks have not run._
<!-- /gen:tools -->

## Gemessene Zahlen

Auf LoCoMo, claude-mem (15.2.0, 15.17.0) wie ausgeliefert gegen dieses Projekt. **Das sind Abrufzahlen, keine Antwortgenauigkeit.**

<!-- gen:bench -->
| Run | Questions | Recall@5 | MRR | ms/query |
|---|---|---|---|---|
| claude-mem 15.2.0 (as shipped), raw turns — measured-by-us | 1,536 | 36.0% | 0.285 | p50 1,699 ms, p95 2,824 ms (idle, 40 queries) |
| claude-mem 15.17.0 (as shipped), raw turns — measured-by-us | 1,536 | 43.5% | 0.377 | mean 1,079 ms (HTTP) |
| Raw turns, all 10 conversations | 1,536 | 57.4% | 0.497 | 3.72 |
| Dataset facts, all 10 | 1,536 | 64.8% | 0.591 | 5.53 |
| Dataset facts, 3 conversations | 383 | 67.4% | 0.620 | 5.80 |
| Dataset facts, 3 conversations, + rerank (bench only) | 383 | 73.9% | 0.686 | 251.16 |
| Dataset facts, all 10, + rerank (bench only) | 1,536 | 72.3% | 0.680 | 646.19 |
| Our rule-extracted facts, all 10 | 1,536 | 57.7% | 0.492 | 4.94 |

_Retrieval only: Recall@5 asks whether the gold evidence is in the top five results. It is not answer accuracy. Every row is measured-by-us on the same LoCoMo questions; no vendor-claimed benchmark number is in this table. Generated from bench/results/2026-10-26/ (bench/claude-mem-baseline.mjs, bench/results/2026-11-11/claude-mem-15.17.0.json, raw-turns.json (hybrid), dataset-facts.json (hybrid+facts), dataset-facts-3-rerank.json (hybrid+facts), dataset-facts-3-rerank.json (hybrid+facts+rerank), dataset-facts-rerank.json (hybrid+facts+rerank), our-facts-rules.json (hybrid+facts)); re-run with `bun scripts/compare-bench.mjs`._
<!-- /gen:bench -->

Die Tabelle so lesen:

- **Recall@5 ist Abruf.** Gefragt wird, ob die richtige Evidenz unter den ersten fünf Ergebnissen ist. Es wird nicht bewertet, ob eine Antwort richtig war.
- **Die Antwortgenauigkeit ist nicht gemessen.** Es gibt noch keine Lese- oder Bewertungsvorrichtung.
- **Der Abstand ist nicht 2×**, wenn beide Systeme dieselben extrahierten Fakten erhalten. Der Geschwindigkeitsunterschied ist größer als der Qualitätsunterschied.
- **Der erste lokale Extraktionslauf ist fehlgeschlagen.** Ollama `llama3.2:1b` beantwortete einen trivialen Aufruf, aber der `facts-v1`-Prompt über ein Zwei-Turn-Fenster lieferte nach 4 min 41 s HTTP 500. Aus diesem Lauf wurde kein Fakt extrahiert.
- **Unser Regelextraktor reproduziert den Faktengewinn nicht.** Er fügte 1.672 Fakten hinzu und verschob Recall@5 von 57,3% auf 57,7%; die Fakten des Datensatzes selbst brachten 7,3 Punkte. Methode, Rohdateien und das negative Ergebnis: [bench/results](../../bench/results/).

## Wie es sich vergleicht

<!-- gen:capabilities -->
| Capability | Aletheia (today) | claude-mem | Mem0 | Zep/Graphiti | Supermemory | Basic Memory |
|---|---|---|---|---|---|---|
| Local-first | yes | yes | yes OSS | partial (Graphiti only) | yes self-host | yes |
| Free | yes | yes OSS | yes OSS | partial (Graphiti free) | yes OSS | yes OSS |
| No account | yes | yes local | yes OSS | yes Graphiti | yes self-host | yes |
| MCP | yes stdio + HTTP | yes | yes | partial (reference servers) | yes | yes |
| REST | yes `/v1` | yes worker API | yes | yes | yes | partial |
| CLI | yes | yes `npx` | partial | no | partial | yes |
| Rules sync to tool files | yes 10 targets | no | no | no | no | partial (AGENTS.md) |
| Import/export between tools | partial (own bundle, claude-mem, Claude Code / Command Code / Codex transcripts, Claude Code auto-memory) | partial (export/import) | partial (platform migration) | partial | partial | yes Markdown |
| Hook capture | yes six hosts; ran in real Claude Code, Command Code and Codex CLI sessions, the other three from docs only | yes | no | no | no | partial |
| Vector search | partial (optional ONNX) | yes Chroma | yes | yes | yes | yes |
| Graph / entity memory | partial (entity rows exist; graph retrieval) | no | yes | yes | UNVERIFIED | yes wikilinks |
| Temporal reasoning | partial (bi-temporal facts, invalidation; as-of query) | partial (dates) | yes | yes | yes | partial |
| Team sharing | partial (self-hosted sync and devices; team mode) | partial (paid) | yes paid | yes paid | yes paid | no |
| Benchmark published and reproducible | partial (retrieval yes; answer no) | no | vendor only | vendor only | vendor only | no |
| Languages supported | 11 (English + 10 machine translations; no native review) | 29 modes, 32 READMEs | SDK | SDK | SDK | SDK |

_Competitor cells are copied from each project's own public documentation, fetched 2026-10-26. Aletheia cells were updated 2026-10-26 from tested features; installer sources are in `docs/25-installers.md`. Cells the source did not state read UNVERIFIED._
<!-- /gen:capabilities -->

## Sync und Remote-MCP

Beides ist selbst gehostet und kostenlos; nichts davon ist zwischen zwei echten Maschinen getestet.

- **Aletheia Sync** ist ein reines Anhänge-Operationsprotokoll mit einem Ergebnis pro Operation, Gerätepaarung, Grabsteinen, Kompaktierung, Purge und bereichsbezogenen Tokens. Die optionale Ende-zu-Ende-Verschlüsselung verschlüsselt Nutzlasten auf dem Gerät vor dem Senden; **sie verbirgt keine Metadaten** wie Geräte-ID, Operationsart, Entitäts-ID, Zeitpunkt oder Chiffratgröße. Unverschlüsselte Konten behalten Klartext-Nutzlasten auf dem Hub. Nur auf Loopback getestet. [docs/29](../../docs/29-sync.md)
- **Remote-MCP** stellt die Lesewerkzeuge (und mit einem `sync`- oder `admin`-Token die Schreibwerkzeuge) über den MCP-Streamable-HTTP-Transport bereit. Jeder Aufruf braucht ein Bearer-Token, ist ratenbegrenzt und schreibt eine reine Anhänge-Auditzeile. TLS wird an einen Reverse-Proxy oder Tunnel delegiert; OAuth ist nicht gebaut. [docs/30](../../docs/30-remote-mcp.md)

## Schnittstellen

| Interface | Where | Use |
|---|---|---|
| MCP (stdio) | `aletheia mcp`, `npx aletheia-mem mcp` or `bun bin/mcp.mjs` | die 14 MCP-Werkzeuge unten (lesen und schreiben), dazu 2 schreibgeschützte Team-Werkzeuge, wenn der Aufrufer zu einem Team gehört |
| MCP (HTTP) | sync hub `/mcp`; main server `/mcp` | dieselben Werkzeuge. Der Sync-Hub braucht ein Bearer-Token mit Geltungsbereich pro Token; der Hauptserver antwortet nur über Loopback oder verlangt `ALETHEIA_API_KEY` als Bearer-Schlüssel, wenn er gesetzt ist und immer im Remote-Modus |
| REST | `/v1/memories`, `/v1/search`, `/v1/timeline`, `/v1/observations/batch`, `/v1/context`, `/v1/events`, `/v1/info`, `/v1/work` | Skripte, CI, jede Sprache. Ist `ALETHEIA_API_KEY` gesetzt, verlangt jede `/api`- und `/v1`-Route ihn als Bearer-Schlüssel; im Remote-Modus braucht `/v1` eine Anmeldung oder den Schlüssel |
| CLI | `bin/aletheia.mjs` | hooks, shell, cron, sync |
| Files | rules sync | each tool's own instruction file |

### MCP tools

| Tool | Purpose | Access |
|---|---|---|
| `search` | Search shared memory | read |
| `timeline` | Show context around a memory | read |
| `get_observations` | Get full memory text by id | read |
| `file_outline` | Gliederung einer Codedatei, um nur einen Zeilenbereich statt der ganzen Datei zu lesen | read |
| `save_memory` | Save a memory | write |
| `session_start_context` | Load session start context | read |
| `fact_history` | Show how a fact changed | read |
| `list_rules` | List standing rules | read |
| `add_rule` | Add a standing rule | write |
| `confirm_rule` | Confirm a rule is still right | write |
| `dismiss_memory` | Dismiss a memory | write |
| `restore_memory` | Restore a dismissed memory | write |
| `work_state_write` | Write a work-state list | write |
| `work_state_read` | Read a work-state list | read |
| `team_brief` | Kurzbericht zu einem Team-Projekt (nur gelistet, wenn der Aufrufer zu einem Team gehört) | read |
| `team_search` | Durchsucht, was Teammitglieder geteilt haben (nur gelistet, wenn der Aufrufer zu einem Team gehört) | read |

## Konfiguration

Alle Einstellungen sind Umgebungsvariablen. Die Vorgaben sind für einen Einzelplatzrechner sicher.

| Variable | Default | Meaning |
|---|---|---|
| `ALETHEIA_PORT` | `37790` | Listen port. |
| `ALETHEIA_HOST` | `127.0.0.1` | Bind address. A non-loopback bind turns on Hub login. |
| `ALETHEIA_DATA_DIR` | `~/.aletheia` | Everything this project writes, including `hub.db`. |
| `ALETHEIA_HUB_DB` | `<data dir>/hub.db` | The shared memory store. |
| `ALETHEIA_API_KEY` | empty | Bearer-Schlüssel. Wenn gesetzt, verlangt ihn jede `/api`- und `/v1`-Route außer Login und Logout (`src/hub/api-key.mjs`). Im Remote-Modus braucht `/v1` eine Anmeldung oder den Schlüssel und `/mcp` den Schlüssel; der Schlüssel muss mindestens 32 Zeichen haben. |
| `CLAUDE_MEM_DB` | `~/.claude-mem/claude-mem.db` | claude-mem's database (read-only; importer and optional legacy viewer). |
| `ALETHEIA_RULES_FILE` | `<data dir>/MY-RULES.md` | The legacy Work view's rules file. |
| `ALETHEIA_PROVIDER` | `none` | `none`, `claude-cli` or an OpenAI-compatible provider. |
| `ALETHEIA_PROVIDERS` | empty | Ordered fallback chain, for example `ollama,openai`. |
| `ALETHEIA_OPENAI_BASE_URL`, `_API_KEY`, `_MODEL` | OpenRouter URL, empty, empty | For `openai` and human copy. |
| `ALETHEIA_OUTPUT_LANGUAGE` | empty | Language for extracted facts and summaries. |
| `ALETHEIA_BUG_COMPAT` | off | `1` reproduces the original's empty observation half. |
| `ALETHEIA_TOOL`, `ALETHEIA_CWD` | | MCP server: names the calling tool and default project. |

## Grenzen und unbestätigte Aussagen

Diese Liste ist die ehrliche Hälfte der README.

- Keine Konfiguration wurde in ihrer Host-Anwendung ausgeführt. „Konfiguration aus der Dokumentation geschrieben, nicht in einer echten Installation getestet.“
- Die CI führt die Testsuite unter Linux, macOS und Windows aus (GitHub-Runner windows-latest, Bun 1.3.10). Unter Windows werden die Hook-Ausführungsprüfungen für Windsurf und Gemini CLI sowie eine Aufräumprüfung für temporäre Ordner übersprungen, und kein echtes Tool wurde ausprobiert. Der Install-Smoke-Test läuft unter Linux und macOS, das Benchmark-Gate nur unter Linux.
- Die Antwortgenauigkeit ist nicht gemessen. Recall@5 ist Abruf, nicht ob eine Antwort richtig war.
- Der Extraktionslauf mit dem 1B-Modell ist fehlgeschlagen; die Fakten unseres Extraktors wurden nur mit dem Regelextraktor gemessen.
- Sync und E2EE sind nur mit temporären Datenverzeichnissen und einem Loopback-Hub getestet. Es wurde kein echter Tunnel und kein zweiter Host verwendet.
- E2EE deckt Nutzlasten ab, nicht Metadaten.
- Bei 50.000 Zeilen lag die Keyword-Suche nach einem FTS-Fix bei p95 108,1 ms; das 50-ms-Ziel ist nicht erreicht.
- Die 10 README-Übersetzungen sind maschinell. Kein Muttersprachler hat sie geprüft.
- „Works with <tool>“ wird für kein Werkzeug behauptet. Nur ein echter Installationstest würde das rechtfertigen.

## Aufbau

```
bin/            server, CLI, MCP server, sync hub, legacy Work ledger CLI
src/
  server.mjs app.mjs source.mjs config.mjs humancopy.mjs      server and the legacy Work API
  readmodel/ ledger/ refresh/ store/ http/                     legacy Work internals
  hub/            store (memories, FTS5, rules, bundles)  rules-sync  tools  importers  capture  compress  mcp  routes  sync
public/         the one UI (index.html, one-ui.*, tabs/, work-view.js);
                work.html and assets/ are the optional legacy viewer
public-hub/     the old Memory Hub assets, still served at /hub/app.js
prompts/ vendor/ the original's skill prompts and Python scripts
test/           the test suite and a synthetic fixture database
docs/           the documents
```

## Dokumentation

Die vollständige Dokumentation liegt unter <https://aletheia.mohamedashrafelsaed.com/docs/>. Maßgeblich ist das Markdown in `docs/`.

1. **Erste Schritte:** [Einführung](../../docs/start/introduction.md) · [Installation](../../docs/start/installation.md)
   · [Schnellstart](../../docs/start/quickstart.md) · [Wie es funktioniert](../../docs/start/how-it-works.md)
   · [Dashboard](../../docs/start/dashboard.md) · [FAQ](../../docs/start/faq.md)
2. **Konzepte:** [Gedächtnismodell](../../docs/concepts/memory-model.md) · [Regeln](../../docs/concepts/rules.md)
   · [Suche](../../docs/concepts/search.md) · [Kontext beim Sitzungsstart](../../docs/concepts/session-context.md)
   · [Datenschutz](../../docs/concepts/privacy.md) · [Fakten](../../docs/33-facts.md) · [Glossar](../../docs/concepts/glossary.md)
3. **Werkzeuge verbinden:** [Übersicht](../../docs/tools/overview.md) · [Claude Code](../../docs/tools/claude-code.md)
   · [Command Code](../../docs/tools/command-code.md) · [Codex CLI](../../docs/tools/codex.md) · [Cursor](../../docs/tools/cursor.md)
   · [Gemini CLI](../../docs/tools/gemini-cli.md) · [Windsurf](../../docs/tools/windsurf.md) · [OpenCode](../../docs/tools/opencode.md)
   · [Claude Desktop](../../docs/claude-desktop.md) · [Weitere Werkzeuge](../../docs/tools/other-tools.md)
4. **Anleitungen:** [Von claude-mem migrieren](../../docs/guides/migrate-from-claude-mem.md)
   · [Regeln einmal schreiben](../../docs/guides/write-rules-once.md) · [Sichern, exportieren, importieren](../../docs/guides/backup-export-import.md)
   · [Als Dienst betreiben](../../docs/guides/run-as-a-service.md) · [Modellanbieter](../../docs/guides/model-providers.md)
   · [Fehlerbehebung](../../docs/guides/troubleshooting.md) · [Sync](../../docs/29-sync.md) · [Remote-MCP](../../docs/30-remote-mcp.md)
   · [Team-Modus](../../docs/31-team.md) · [Anfragen und Ziele](../../docs/32-requests.md)
5. **Referenz:** [CLI](../../docs/reference/cli.md) · [MCP-Werkzeuge](../../docs/reference/mcp-tools.md)
   · [Konfiguration](../../docs/reference/configuration.md) · [Hooks](../../docs/reference/hooks.md) · [HTTP-API](../../docs/03-http-api.md)
   · [Installer](../../docs/25-installers.md) · [Regelziele](../../docs/verification/rules-targets.md)
6. **Vergleiche:** [Aletheia im Vergleich zu claude-mem](../../docs/compare/aletheia-vs-claude-mem.md)
   · [Weitere Gedächtniswerkzeuge](../../docs/compare/memory-tools.md) · [Gedächtnisoptionen für Claude Code](../../docs/compare/claude-code-memory.md)
7. **Projekt:** [Benchmarks](../../docs/project/benchmarks.md) · [Status und Grenzen](../../docs/project/status-and-limits.md)
   · [Abhängigkeiten und Lizenzen](../../docs/dependencies.md)
8. **Interna:** [Architektur](../../docs/01-architecture.md) · [Datenmodell](../../docs/02-data-model.md)
   · [Frontend](../../docs/06-frontend.md) · [Betrieb](../../docs/07-operations.md)

KI-Werkzeuge können [llms.txt](https://aletheia.mohamedashrafelsaed.com/llms.txt) lesen, oder [llms-full.txt](https://aletheia.mohamedashrafelsaed.com/llms-full.txt) für alle Seiten in einer einzigen Datei.

## Mitwirken

Der nützlichste Beitrag ist ein Bericht aus einer echten Installation: Eröffne ein Issue mit dem Werkzeug, seiner Version, dem ausgeführten Befehl und dem, was das Werkzeug getan hat. Siehe [CONTRIBUTING.md](../../CONTRIBUTING.md). Führe vor einem Pull Request `bun test` und `bun scripts/gen-tables.mjs --check` aus. Eine neue Laufzeitabhängigkeit braucht einen Grund.

## Lizenz

Apache-2.0. Siehe [NOTICE.md](../../NOTICE.md) für das, was von claude-mem stammt. Nicht mit den claude-mem-Autoren oder Anthropic verbunden und von ihnen nicht unterstützt.

## Autor

Entwickelt von [Mohamed Ashraf Elsaed](https://mohamedashrafelsaed.com), Technical Lead und Backend-Architekt in Kairo. Projektseite und weitere Werkzeuge: [mohamedashrafelsaed.com/projects/aletheia/](https://mohamedashrafelsaed.com/projects/aletheia/).
