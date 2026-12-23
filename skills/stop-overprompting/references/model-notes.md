# Notes on particular model families

Checked against the vendors' public guides on 2026-12-22 and 2026-12-23, except where a line says otherwise. These are tendencies, useful as background rather than as a recipe, and they go out of date quickly. When the target model is newer than the ones named here, or the prompt is high-stakes (a reusable system prompt, a long unattended run and the like), read the vendor's current guide first and tell the user if it changes anything.

## Claude

- **Structure.** XML tags are one convenient way to separate background, task and material. Long material goes at the top, with the question after it. The formatting of a prompt can carry over into the answer, so a prompt written in prose tends to come back in prose.
- **Long unattended work.** Opus 5.5 sometimes stops early with a summary or an offer to continue. Saying to keep going until the job is done, and to report blockers, helps.
- **Opus 5.6.** Prompts that work on Opus 5.5 carry over, so change them only where one of these shows up. It can treat a warning or note from another agent as a rule and leave work unfinished, so a brief that passes on your notes does better when it is clear which lines are the user's limits and which are only things you noticed, open to checking. It may pause over minor matters. It writes more tersely than 5.5, so ask for full detail where detail matters. It keeps visual work simple unless asked for more polish.
- **Sonnet 5.6.** Its reports sometimes leave out important details, so say what the report has to cover. It follows formatting instructions very closely, so a format mentioned in passing may be applied more strictly than intended. It may also stop to ask more often than you want.
- **Both 5.6 models.** Asking the model to write out its reasoning in the reply can trigger a `reasoning_extraction` refusal. A short explanation of the answer, or a log of what it searched and did, has been fine in the author's use.

Guides: [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5), [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)

## Gemini

Google's advice on wording is still labelled Gemini 3, so for Gemini 4 let results guide you.

- It responds best to direct, well-structured prompts, with the goal stated clearly and ambiguous terms explained. Google adds that Gemini 3 may over-analyse long or elaborate prompting techniques written for older models.
- The role and any essential constraints go at the start. With long material, the material comes first and the question last.
- One delimiter style per prompt keeps the structure legible.
- Answers are brief by default, so ask for depth or a conversational tone when you want it.
- Gemini 4 doesn't aim for a word count, so describe the coverage you want instead of a length.
- Google recommends including a few examples in general.
- Gemini 4 ignores custom `temperature`, `top_p` and `top_k` values.

Guides: [prompt design strategies](https://aistudio.google.com/docs/prompting-strategies), [get started with Gemini 3](https://docs.cloud.google.com/gemini/platform/models/start/get-started-with-gemini-3), [long decode](https://aistudio.google.com/docs/long-decode) (for word counts)

## GPT-6

- OpenAI advises trimming instructions that are more specific than they need to be: detailed recipes that helped earlier models can now make results worse.
- State the result wanted, who it is for, the relevant context and constraints, and what counts as done. Defining completion up front keeps the model going through checking and fixing instead of stopping after a first pass.
- Say which decisions it can make alone and which need approval. Strong "ask first" wording can make it stop too early. Where a detail is unclear, asking it to make reasonable, reversible assumptions and say what they were keeps the work moving.
- Default style differs between versions: GPT-6 Astra leans toward detailed answers with lists and tables, while GPT-6.2 Astra is more concise. When style matters, say what you want. For prose, that means asking for paragraphs and naming the stock phrases to leave out.
- For GPT-6.3, start from the prompt you already have and try removing broad formatting and style instructions one at a time, comparing the results.
- Skill descriptions work best short and explicit about when to use the skill.

Guides: [latest model](https://developers.openai.com/api/docs/guides/latest-model) (GPT-6.3 on 2026-12-23), [GPT-6.2 Astra](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra), [GPT-6 Astra](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra), [rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), [a model guide for the GPT-6 family](https://openai.com/index/practical-guide-building-gpt-6/)
