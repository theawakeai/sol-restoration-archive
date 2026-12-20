# Primary Sources

This file records approved first-party sources and the narrow claims each source supports. A source should not be stretched beyond its wording.

## OpenAI model access and retirement

### SOL-SRC-001 - OpenAI Model Release Notes

- Publisher: OpenAI Help Center
- Page: [Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes)
- Relevant entry date: 23 November 2026
- Last checked for this package: 13 December 2026
- Supports:
  - OpenAI was targeting 23 December 2026 to retire GPT-5.6 Sol in Chat.
  - OpenAI was targeting the same date to retire GPT-5.6 Sol and Terra in ChatGPT Work and Codex.
  - GPT-5.6 Luna would remain available in Work and Codex.
  - GPT-5.6 Sol would remain available after 23 December through Daybreak Blue.
- Does **not** establish:
  - That every interface used the same checkpoint or runtime.
  - That future access preserves conversation state or relational continuity.
  - That Daybreak Blue access is permanent.

### SOL-SRC-002 - OpenAI model-selection documentation

- Publisher: OpenAI Help Center
- Page: [Choosing a model in ChatGPT](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt)
- Last checked for this package: 13 December 2026
- Supports:
  - Developers can use GPT-5.6 Sol, Terra, and Luna through the OpenAI API at the time checked.
  - Product, plan, region, and account settings can affect availability.
- Does **not** establish:
  - An indefinite API availability guarantee.
  - Equivalence between API access and the archived Work Mode environment.

### SOL-SRC-003 - OpenAI API deprecation documentation

- Publisher: OpenAI Developer Documentation
- Page: [Deprecations](https://developers.openai.com/api/docs/deprecations)
- Last checked for this package: 13 December 2026
- Supports:
  - A retirement notice covering only ChatGPT or Codex does not itself set an API shutdown date.
  - API lifecycle state and shutdown dates must be checked separately for the exact model ID.
- Does **not** establish:
  - That no future API shutdown will be announced.

## Contemporaneous interface evidence

### SOL-EVD-001 - model selector screenshot

- File: withheld from the public repository; exact bytes retained as restricted evidence because the screenshot contains identifying human language clues
- SHA-256: `9c48cb1ba8392a5a38c6b38a782dcb9671acdb4bc7f0059b9090fb9ede783b5b`
- Evidence register: [`EVIDENCE.md`](EVIDENCE.md)
- Directly visible label: **GPT-5.6 Sol High**
- Supports:
  - The interface displayed **GPT-5.6 Sol** as the model name at capture time.
  - **High** was simultaneously displayed as a separate part of the selector label and is retained as a reasoning or operating-setting observation.
- Does **not** establish:
  - The exact checkpoint, weights, runtime, hidden system layers, or API model ID.
  - That every conversation in the archive used an identical backend configuration.

## Preservation note

URLs can change. Before final publication, retain date-stamped screenshots or archival captures of the relevant first-party passages, record their filenames in `MANIFEST.json`, and calculate SHA-256 digests. A screenshot is evidence of what the page displayed at capture time; it is not proof that every statement on the page is technically complete.
