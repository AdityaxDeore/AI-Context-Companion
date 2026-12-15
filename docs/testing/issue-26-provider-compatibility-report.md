# Issue #26 – AI Provider Compatibility Testing Report

## 1. Overview

This report documents manual compatibility testing of AI Context Companion v1.3.0 across seven AI providers.

Testing focused on provider detection, Chat Handoff, Code Handoff, checkpoint insertion, clearing generated handoff state, and usage tracking.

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

These checks were also rerun after the documentation changes, and all three passed again.

## 4. Provider Detection Verification

Provider detection was checked by opening each AI provider website, opening the Context Companion extension, and inspecting the provider label in the Improve interface.

| Provider | Result | Observation |
|---|---|---|
| ChatGPT | PASS | Improve interface displayed `For chatgpt`. |
| Claude | PASS | Improve interface displayed `For claude`. |
| Gemini | PASS | Improve interface displayed `For gemini`. |
| DeepSeek | PASS | Improve interface displayed `For deepseek`. |
| Perplexity | PASS | Improve interface displayed `For perplexity`. |
| Grok | PASS | Improve interface displayed `For grok`. |
| Copilot | FAIL | Improve interface did not display the provider name. The behavior persisted after refreshing the page. |

### Copilot detection observations

- Copilot was tested in the same normal Chrome profile used for the other six providers.
- Chrome extension site access was allowed for Copilot.
- Refreshing the Copilot page did not resolve the missing provider label.
- Filtering the DevTools Console for `Context Companion` and `chrome-extension` produced no visible messages.
- The root cause was not established.

The provider label was used as the observable indicator for this manual detection check. This result does not establish whether all internal provider-detection paths are failing.

## 5. Chat Handoff Results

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

## 6. Code Handoff Results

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

## 7. Checkpoint Results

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

## 8. Clear Button Results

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

## 9. Usage Tracking

A synthetic ChatGPT prompt was used:

`What is a Python dictionary? Explain with one simple example.`

The extension displayed:

- Local usage count: 1/80 turns.
- Estimated usage: approximately 1%.
- Tracking window: 3 hours.

Local turn tracking was observed working for this ChatGPT test. Other provider usage tracking was not verified in this test session.

## 10. Issues and Observations

### Copilot provider detection

The Improve interface did not display the Copilot provider label, even after refreshing the page and confirming extension site access.

No matching extension-related messages were visible when filtering the DevTools Console. The root cause remains unknown.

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

## 11. Privacy and Test Data

- Only synthetic conversation content was used.
- The Code Handoff test used a simple sample Python file.
- No real API keys, credentials, or private project files were used.
- Transferred messages were not intentionally sent to destination providers.

## 12. Compatibility Matrix Review and Limitations

The repository README documents compatibility for seven providers across Chat Handoff and the in-chat bar, local turn tracking, usage API/reply reader, and source code capture.

Manual testing in this report covered provider labels in the Improve interface, Chat Handoff, Code Handoff, checkpoint insertion, Clear behavior, and a limited usage-tracking check.

The following compatibility claims were not fully verified:

- In-chat bar behavior was not separately tested.
- Claude-specific usage API and reply-reader behavior were not tested.
- Local turn tracking was observed only for ChatGPT.
- Provider-specific source-code capture support was not independently compared against every README matrix entry.

The README compatibility matrix was reviewed as the reference for the manual testing scope. Features not explicitly tested should be treated as unverified rather than confirmed supported or unsupported.

## 13. Overall Summary

Provider labels were observed for ChatGPT, Claude, Gemini, DeepSeek, Perplexity, and Grok in the Improve interface. Copilot's provider label was not displayed.

The main handoff workflows were successfully tested across ChatGPT, Claude, Gemini, DeepSeek, Perplexity, and Grok.

Copilot showed reproducible insertion failures across Chat Handoff, Code Handoff, and Checkpoint testing.

The Clear operation behaved as expected in the tested scenario. ChatGPT local turn tracking was observed working. Other provider usage tracking and several README compatibility claims remain unverified.

Compilation, automated tests, and production build passed both before and after the documentation changes.

No application implementation code was modified during this testing work.

## 14. Scope and Limitations

This report records observed behavior for the tested browser, extension version, date, synthetic inputs, and provider sessions.

It does not claim exhaustive compatibility across all provider accounts, browser versions, or future releases.

Features not explicitly tested should not be interpreted as supported or unsupported based on this report alone.