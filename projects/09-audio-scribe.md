# Audio Scribe

**Summary:** Browser-based tool that records or accepts audio and turns it into a verbatim transcript with speaker labels, plus a short summary, using a multimodal LLM. It was built as an internal productivity aid for meetings and interviews. *Status: prototype.*

**Stack:** TypeScript, React 19, Vite, the Google Gemini API (`@google/genai`), OAuth sign-in, browser MediaRecorder, Web Audio, IndexedDB. Client-only prototype.

**Role:** Design, prompt engineering and front-end build.

## Architecture

```mermaid
flowchart LR
  A["Staff user"] --> B["Sign-in gate"]
  B --> C["Web app UI"]
  C --> D["Mic recorder"]
  C --> E["Audio file upload"]
  D --> F["Segmenter"]
  E --> F
  F --> G[("Browser local cache")]
  F --> H["LLM service client"]
  H --> I["Cloud multimodal LLM"]
  I --> H
  H --> J["Transcript and summary"]
  J --> K["Playback and viewer"]
  J --> L["Copy or text export"]
```

## How it works

```mermaid
sequenceDiagram
  participant U as User
  participant A as Web app
  participant S as Local cache
  participant L as Cloud LLM
  U->>A: Start recording
  A->>S: Save audio segment
  U->>A: Complete session
  loop Each segment
    A->>L: Audio, context, previous-segment summary
    L-->>A: Schema-constrained JSON transcript
  end
  A-->>U: Merged result
  U->>A: Sign out or reset
  A->>S: Clear cache
```

1. Audio is recorded live or uploaded, then split into segments with silence-aware chunking under size and time limits.
2. Each segment is cached locally for crash recovery, then sent to the LLM with session context, a custom vocabulary and a summary of the previous segment.
3. The LLM returns structured JSON with a title, a summary and speaker segments. The segments are merged into one continuous transcript.

## Highlights

- **Continuity across segments.** Passing the previous segment's summary forward keeps speakers and context consistent across long sessions.
- **Constrained output.** Prompts ask for verbatim text and discourage invented content. Output is validated against a schema, which checks structure only, not factual accuracy, so a human still reviews it.
- **Custom term lists** for each session, which improve accuracy on specialised words.
- **Original-language transcription or translation to English.**
- **Resilience.** Silence auto-stop, retry with backoff, and recovery of unsaved sessions.
- **Prototype-level session hygiene.** Local data is cleared on sign-out or reset. This is a convenience, not a compliance control.

## Lessons learned

- Sending long audio as context-linked chunks beats one large request on both reliability and accuracy.
- Production use of a tool that processes recorded speech would need a hardened server-side architecture, consent capture and human review.
