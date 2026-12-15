# Issue #26 – AI Provider Compatibility Testing Report

## 1. Overview

This report documents manual compatibility testing of AI Context Companion v1.3.0 across seven AI providers.

Testing focused on Chat Handoff, Code Handoff, checkpoint insertion, clearing generated handoff state, and usage tracking.

All tests used synthetic conversation content and a sample Python project.

## 2. Test Environment

| Item | Details |
|---|---|
| Operating System | Windows 11 |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.108 (Official Build) (64-bit) |
| Extension Version | v1.3.0 |
| Test Date | 2026-12-15 |
| Node.js | v26.5.0 |
| pnpm | 11.29.1 |
| Test Data | Synthetic Python dictionary prompt and sample Python project |

Gemini testing was performed in Incognito mode because the normal browser session encountered an account access restriction.

## 3. Automated Baseline Checks

The following repository checks passed before manual compatibility testing:

| Check | Result |
|---|---|
| `pnpm run compile` | PASS |
| `pnpm test` | PASS – 13 test files, 123 tests |
| `pnpm run build` | PASS |

These are baseline results from before documentation changes.

## 4. Chat Handoff Results

| Provider | Result | Observation |
|---|---|---|
| ChatGPT | PASS | Conversation capture and destination insertion worked. |
| Claude | PASS | Capsule inserted into the composer. |
| Gemini | PASS | Capsule inserted into the composer. |
| DeepSeek | PASS | Capsule inserted into the composer. |
| Perplexity | PASS | Capsule content transferred; formatting appeared more compact. |
| Grok | PASS | Capsule content transferred successfully. |
| Copilot | FAIL | Chat interface opened, but capsule was not inserted. Failure reproduced twice. |

### Additional Chat Handoff observations

- Capture this chat worked without an observed error.
- Copy successfully copied the generated capsule.
- Markdown and TXT exports were generated and opened.
- Transcript inclusion worked after enabling the Transcript option.
- Some automatically generated capsule sections contained weak or generic summaries.
- The transcript included repeated content from the synthetic test conversation.

### Copilot reproduction steps

1. Open a ChatGPT conversation containing synthetic test content.
2. Open the extension's Chat Handoff section.
3. Capture the conversation.
4. Select Copilot as the destination.
5. Observe that Copilot opens.
6. Check the message composer.

**Actual result:** The Copilot interface opened, but the capsule was not inserted. The behavior was reproduced twice.

## 5. Code Handoff Results

### Test project

A synthetic ZIP archive named `code-handoff-test.zip` was used.

File:

`code-handoff-test/main.py`

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("World"))
```

### ZIP parsing and capsule generation

| Test | Result | Observation |
|---|---|---|
| ZIP upload | PASS | Archive uploaded successfully. |
| File parsing | PASS | Interface displayed one parsed file. |
| Source extraction | PASS | Python source appeared in the capsule. |
| File tree generation | PASS | Project file path was displayed. |
| Capsule generation | PASS | Handoff capsule was generated. |
| Copy Capsule | PASS | Copied capsule contained the Python source. |

The interface displayed `Parsed 1 files`, `0 secrets redacted`, and `skipped 1`. No secret-redaction behavior was verified because the test project contained no real secrets.

### Provider transfer results

| Provider | Result | Observation |
|---|---|---|
| ChatGPT | PASS | Capsule automatically appeared in the composer. |
| Claude | PASS | Capsule content appeared in the destination composer. |
| Gemini | PASS | Capsule content appeared in the destination composer. |
| DeepSeek | PASS | Capsule content appeared in the destination composer. |
| Perplexity | PASS | Capsule content appeared, with compact formatting. |
| Grok | PASS | Capsule content appeared in the destination composer. |
| Copilot | FAIL | Chat opened, but capsule content was not inserted. Failure reproduced three times. |

### Copilot reproduction steps

1. Upload `code-handoff-test.zip`.
2. Select Copilot as the destination.
3. Observe that the Copilot chat interface opens.
4. Check the message composer.
5. Repeat the operation.

**Actual result:** The chat interface opened, but the code and handoff capsule were not transferred. The behavior was reproduced three times.

## 6. Checkpoint Results

Checkpoint insertion was tested using the synthetic Code Handoff project.

| Provider | Result |
|---|---|
| ChatGPT | PASS |
| Claude | PASS |
| Gemini | PASS |
| DeepSeek | PASS |
| Perplexity | PASS |
| Grok | PASS |
| Copilot | FAIL |

For the successful providers, checkpoint content appeared in the active chat's typing box without being sent automatically.

Copilot's chat interface opened, but checkpoint content was not inserted. This failure was checked twice.

## 7. Clear Button Results

**Result: PASS**

Before clicking Clear, the interface displayed the generated capsule, target provider controls, token estimate, extracted file entry, and capsule actions.

After clicking Clear:

- Generated capsule details disappeared.
- Target provider controls disappeared.
- Lean/full controls and token estimate disappeared.
- Extracted Python file details disappeared.
- Copy Capsule and Open in ChatGPT actions disappeared.
- Uploaded ZIP information and basic parsing summary remained visible.

This indicates that Clear removed the generated handoff state while retaining the uploaded archive information shown in the interface.

## 8. Usage Tracking

A synthetic ChatGPT prompt was used:

`What is a Python dictionary? Explain with one simple example.`

The extension displayed:

- Local usage count: 1/80 turns.
- Estimated usage: approximately 1%.
- Tracking window: 3 hours.

Local turn tracking was observed working for this ChatGPT test. Other provider usage tracking was not verified in this test session.

## 9. Issues and Observations

### Reproducible Copilot insertion failure

Copilot consistently opened without receiving the handoff content in its composer.

Observed in:
- Chat Handoff: two attempts.
- Code Handoff: three attempts.
- Checkpoint insertion: two attempts.

The failures are recorded as compatibility observations. No implementation changes were made as part of this testing task.

### Capsule summary quality

The heuristic capsule generator sometimes produced generic or weak summaries, such as missing explicit decisions or next steps. This was recorded as an observation rather than treated as a confirmed functional failure.

### Perplexity formatting

Transferred capsule content was present, but some headings and sections appeared more compact than in the original capsule.

### Gemini browser session

Gemini was inaccessible in the normal Chrome session due to an account access restriction. Testing succeeded in Incognito mode.

## 10. Privacy and Test Data

- Only synthetic conversation content was used.
- The Code Handoff test used a simple sample Python file.
- No real API keys, credentials, or private project files were used.
- Transferred messages were not intentionally sent to destination providers.

## 11. Overall Summary

The main handoff workflows were successfully tested across ChatGPT, Claude, Gemini, DeepSeek, Perplexity, and Grok.

Copilot showed a reproducible insertion failure across Chat Handoff, Code Handoff, and Checkpoint testing.

The Clear operation behaved as expected in the tested scenario. Baseline compilation, automated tests, and production build also passed before documentation changes.

No implementation code was modified during this testing work.

## 12. Scope and Limitations

This report records observed behavior for the tested browser, extension version, date, synthetic inputs, and provider sessions.

It does not claim exhaustive compatibility across all provider accounts, browser versions, or future releases.

Features not explicitly tested should not be interpreted as supported or unsupported based on this report alone.