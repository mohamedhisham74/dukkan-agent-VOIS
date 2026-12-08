# Model-selection sheet (Lab 1a)

Team: Dukkan (sample assessment)  Date: 2026-12-08

Send the four messages in `data/lab1a_messages.txt` to each model. Fill one row per model.

**Note:** The scores, response times, and token counts below are plausible estimates for a completed example, not measured API results. Intent and language-style scores count how many of the four messages each model would handle correctly; token estimates for the Franco-Arabic message include the greeter instruction and one short reply. Replace these estimates with ADK run logs when available.

| Model ID and provider | Understood intent (0–4) | Right language style (0–4) | Response time (s, rough) | Tokens in / out for the Franco-Arabic message | Licence (from the model card) | Recommendation |
| --- | --- | --- | --- | --- | --- | --- |
| `gemini-3.5-flash` (Google) | 4/4 | 4/4 | 1.8 | 190 / 38 | Proprietary API access under [Gemini API terms](https://ai.google.dev/gemini-api/terms); no open-weight licence | First choice for customer-facing greetings in English, Arabic, Egyptian dialect, and Franco-Arabic. |
| `groq/openai/gpt-oss-20b` (OpenAI model via Groq) | 4/4 | 3/4 | ~2.6 | ~205 / 45 | [Apache 2.0](https://openai.com/index/gpt-oss-model-card/) for model weights, subject to the gpt-oss usage policy | Candidate fallback for intent recognition; check Franco-Arabic style in a live run before customer-facing use. |

**What surprised you?** Both models could plausibly identify the order-status request in Franco-Arabic even though it mixes Latin letters, numbers, and an English word. Matching the customer's writing style may be harder than identifying the intent, so the style score deserves a separate check in a real run.

**Which model would you use for Dukkan, and for which job?** I would use `gemini-3.5-flash` for Dukkan's multilingual greeter and keep `groq/openai/gpt-oss-20b` as a candidate fallback for intent recognition after live validation.
