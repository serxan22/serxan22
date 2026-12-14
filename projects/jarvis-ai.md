# JARVIS AI

> Azerbaijani-first conversational voice assistant for macOS.

**Project type:** Personal AI-assisted engineering project  
**Platform:** macOS / Apple Silicon  
**Status:** Local prototype; portfolio documentation. Source distribution is pending.

## Problem

Many voice assistants are optimized for English and offer limited control over local desktop workflows. JARVIS explores Azerbaijani-language interaction alongside a local-first command layer and real-time cloud AI.

## Architecture

```mermaid
flowchart TD
    A[Microphone] --> B[Local activation and audio gate]
    B --> C{Command routing}
    C --> D[Local tools]
    C --> E[Real-time AI provider]
    E --> F[Validated tool requests]
    F --> G[Permission and confirmation checks]
    G --> D
    D --> H[Local SQLite storage]
    E --> I[Audio output]
    D --> I
```

Conceptual architecture based on the recorded development and test evidence, rather than a generated source-code dependency graph.

## Engineering decisions

| Area | Approach |
| --- | --- |
| Desktop runtime | Electron and Node.js |
| Native integration | Swift helper for macOS |
| Voice | Gemini and OpenAI provider adapters |
| Activation | Local wake detection before cloud session |
| Memory | SQLite-backed persistent storage |
| Automation | Fixed tool allowlist and argument validation |
| Privacy | Explicit confirmation for private tools; encrypted secret storage |
| Audio | Interruption, echo handling and speaker selection |
| Maintenance | Staged update, launch probe, backup and rollback |

## Testing

A recorded local development run on December 3–4, 2026 reported 22 passing automated tests, with zero failures. Coverage included:

- Settings validation and local Azerbaijani command routing
- SQLite CRUD and reminders
- Tool allowlist, argument validation and private-operation confirmation
- PCM audio processing, audio gating and output selection
- Gemini and OpenAI adapter behavior
- Network failure fallback
- Spotify controls and echo detection
- Authenticated LAN requests and CSRF rejection

These are historical development results, not a live CI badge or an independent certification. The suite has not been rerun for this portfolio publication. Physical microphones, Bluetooth speakers, cloud credentials and real-world latency require separate testing.

## Development lessons

The initial packaging process encountered macOS Electron framework signing issues. The later 2.1 updater incorporated staged builds, isolated launch checks and rollback logic to reduce the risk of replacing an existing application with a broken update.

## Distribution and security

Source code and binaries are not included in this portfolio entry. Before public release, the project requires a review of credentials, OAuth tokens, personal databases, logs, third-party assets and dependencies. Public installation instructions and a license should be added with the verified source.

## Future work

- Publish a sanitized source repository and reproducible setup guide.
- Add continuous integration and automated regression tests.
- Benchmark activation accuracy and response latency in Azerbaijani.
- Document operating-system permissions and provider configuration.
- Record a demonstration using non-sensitive sample data.

[Back to profile](../README.md)
