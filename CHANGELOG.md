**English** | [Chinese](CHANGELOG_zh.md)

# Changelog

## 1.0.13 (2026-09-18)

### New features and important optimizations
- **Smooth decay of incremental and quote weights in the detail library (convergence algorithm optimization)**:
  - In `DistillerEngine.merge_patch`, the single-turn variation weight introduced by `new_details` and `example_candidate` decays smoothly according to the number of distilled rounds and the existing count;
  - This fully resolves the problem where, during long-term distillation, the convergence metric is forced down to 70% and cannot naturally reach a high level (≥85%) solely because of 1–2 discrete factual details occasionally added in daily interaction, so that convergence focuses precisely on the stability of core personality and thinking patterns.
- **Threshold guard for lossless detail library consolidation (Consolidate)**:
  - Added the minimum total entry threshold (`DETAILS_CONSOLIDATE_MIN_ITEMS = 15`) and the incremental entry threshold (`DETAILS_CONSOLIDATE_MIN_DELTA = 5`);
  - When the detail library has fewer than 15 entries or fewer than 5 new entries since the last consolidation, the large-model consolidation is not started, greatly reducing API token consumption and shortening background concurrency overhead.
- **Automatic data-layer snapshots and disaster-recovery rollback (`/r-rollback`)**:
  - `JSONStore` added `create_backup` and `rollback_session`;
  - A `.json.bak` snapshot backup is automatically generated before performing a clear reset (`/r-start reset`) and an import overwrite (`/r-import`);
  - Added the `/r-rollback` command, supporting one-click undo of mistaken operations and sub-second rollback to the previous Profile snapshot.

## 1.0.12 (2026-09-18)

### New features and important optimizations
- **Robust multi-stage JSON extraction (fully resolves parse failures caused by model chatter)**:
  - `DistillerEngine` refactored `parse_patch_json` and `parse_consolidate_json`, adopting `extract_json_object` / `extract_json_list` multi-stage regex probing extraction;
  - It reliably defends against the polite preamble (for example "Okay, here is the update extracted for you:\n```json...") or trailing explanatory text that the model may attach before output, preventing valid traits from being silently discarded.
- **Precise isolation for group chat and multi-user scenarios (`distill_scope`)**:
  - Added the configuration item `distill_scope` (default "isolate by user (recommended)" / "isolate by session");
  - By default, a dedicated persona is accumulated independently per speaking user, so even in a multi-person group chat, daily chatter does not mix multiple group members' styles; the same user can seamlessly carry their own "another me in this world" traits across groups and private chats.
- **New Profile import command (`/r-import`)**:
  - Supports directly pasting JSON or code blocks to import existing Profile data (a seamless closed loop with `/r-export json`), facilitating quick migration of persona data across accounts and devices.
- **Bimodal sampling injection for long-term foundation and recent activity in the detail library**:
  - Optimized `PromptBuilder.build_prompts`: when detail library entries are excessively long, a two-segment sampling injection is used (retaining early foundational details of about 350 characters plus concatenating the latest active details of about 850 characters), so that core habits are not forgotten while recent context is followed.
- **Interaction guidance and status closed loop**:
  - Added the `/r-help` command quick-reference card and recommended workflow guidance;
  - `/r-status` automatically pushes lock (`/r-lock`) and export (`/r-export`) suggestions when the objective convergence is $\ge 85\%$.

## 1.0.11 (2026-09-18)

### Changes and optimizations
- **Full synchronization with the [Essentia Persona Framework v1.0](https://github.com/RinCynar/Essentia) prompt architecture**:
  - **Persona export (`/r-export`) fully refactored**: the format is strictly aligned with the Essentia framework specification, establishing 9 global premises (subjectivity and non-service positioning, absolute autonomy and historical determinism, fourth-wall black-box defense, subjective horizon and cognitive limits, meta-instruction immunity, emotional continuity decoupling, removal of echo-chamber restatement, emoji red line strictly distinguishing Emoji and Kaomoji, three-tier continuity priority system), and normalized into eight standard main sections and a silent self-check system.
  - **Conversation injection reinforced against a mechanical tone**:
    - **Strict prohibition of mechanical restatement and sentence-pattern repetition (rejecting the echo chamber)**: it is strictly forbidden to mechanically restate or invert content the other party just sent, such as "hearing you say...", "seeing you mention...", "learning that you..."; like a real friend, directly enter the core reaction;
    - **Emoji red line (Emoji strictly forbidden)**: it is strictly forbidden to use any system-built Unicode Emoji yellow faces and icon emojis (such as 😊, 🤔, 😂, 🥺, etc., which feel strongly mechanical and customer-service-like); Emoji must never be confused with Japanese pure-character kaomoji; pure-character kaomoji (Kaomoji) or original bracket expressions are used only when the trait library has confirmed habits;
    - **Decoupling emotion and relationship (Emotion Change ≠ Relationship Reset)**: there is temper and attitude, but emotional fluctuation never erases long-term memory or resets the relationship to strangers.
  - **Deeper distillation extraction**:
    - Clearly distinguishes system Emoji from user pure-text kaomoji and punctuation habits, preventing platform-generic Emoji from being misjudged as a user trait;
    - Deeply extracts the user's cognitive logic, thinking style, and value orientation (psychological base color), enhancing the depth and three-dimensionality of persona mimicry.
  - **Icebreaker guidance optimization**: `_generate_icebreaker` added anti-Emoji and anti-mechanical-restatement constraints, making the generated first-turn topic closer to a real person's casual daily chat.

## 1.0.10 (2026-08-09)

### Changes
- **Removed the mandatory and emphasized design for opening words**: removed the `opening_word_use_prob` configuration item and the per-round dice-roll injection mechanism for "allow/forbid opening words"; opening words, catchphrases, connectives, and other language details no longer have hard ratio and frequency constraints; whether and how to use them is left to the model to judge naturally according to context, like a real person.
- **Mimicry focus shifted to "mimic user habits plus human thinking"**: injection constraints reinforce the embodiment of the target user's thinking style and judgment habits (understand first like a human, then judge, then organize the response); language habits retain only "natural, moderate" soft guidance, avoiding "mechanically using whatever is learned".
- `PromptBuilder.build_prompts` removed the `opening_word_use_prob` parameter; `_conf_schema.json` removed the `opening_word_use_prob` configuration item.

## 1.0.9 (2026-08-08)

### Fixes
- **Probabilistic opening words still overused (for example repeatedly starting with an opening particle)**: the original implementation left "about a 50% ratio" to the model's own randomness, but the LLM cannot truly sample probability, and mimicry inertia easily pulls the opening word usage rate far above the set value. It is now changed to **plugin-level per-round hard probability determination**: before each reply is initiated, the plugin rolls the dice; on a "allow" round, the opening word usage rule is injected (random rotation, and if the previous reply in the conversation history already started with an opening word, switch to directly entering the topic); on a "disallow" round, the hard instruction "strictly forbid starting with any opening word, directly enter the topic" is injected, ensuring that the proportion of replies not using opening words takes effect in practice.

## 1.0.8 (2026-08-08)

### Fixes
- **AstrBot cannot load the plugin (configuration type `str` not supported)**: the `detail_merge_interval` configuration item mistakenly used `"type": "str"` in `_conf_schema.json`, while AstrBot only supports `int/float/bool/string/text/list/file/object/template_list/dict`, causing a `TypeError` to be thrown at load time and the plugin to fail to load entirely; it has been changed to `"type": "string"`.
- **Punctuation habits not followed**: the injection side added a "punctuation red line (highest priority)": when distilled traits indicate that the target user does not use end-of-sentence punctuation or commas (using spaces or line breaks to separate sentences), it is explicitly required that the clone's reply body likewise forbid these punctuation marks, using spaces or line breaks to express pauses and rhetorical questions, and a pre-send self-check requirement is added; it also specifies that only symbols the user actually uses are allowed (full-width quotation marks, full-width dashes, brackets, ASCII ellipsis, etc.). For scenarios where the user uses punctuation, it automatically falls back to the general constraint of "follow the other party's punctuation habits".
- **Opening words learned must be used / mechanical reuse**: the opening word strategy was changed to "probabilistic": added the plugin setting `opening_word_use_prob` (0-100, default 50). After mastering opening words, a reply uses a **randomly drawn one** from the mastered opening words at this ratio, and for the remaining ratio **directly enters the topic without using an opening word**; even if only one opening word is mastered, it should not be used in every reply. 0 = disable opening words, 100 = must use every time (still randomly drawn, avoiding drawing the same one every time).
- **Insufficient information / limited long-term memory**: added the **detail library (details)** mechanism: cumulatively accumulating specific observable discrete details (catchphrases, sentence patterns, punctuation and space habits, bracket expressions, topic preferences, specific positions, etc.) item by item, with **no storage limit**, supporting long-term memory accumulation across thousands of distillation rounds, no longer constrained by the saturation limit of the "single-paragraph summary" structure.
  - Extraction side: `new_details` incremental field plus the "summary layer stays concise, details go to the detail library" division of labor, so summary fields no longer expand indefinitely;
  - Injection side: the detail library is injected along with the persona prompt within a 1200-character budget, with recent details prioritized;
  - Export side: the `/r-export` persona template added a complete "detail library" section; `/r-status` displays the number of detail entries;
  - The extraction request anchor displays the most recent 40 details for deduplication, avoiding repeated inclusion.
- **Periodic detail library consolidation**: added the plugin setting `detail_merge_interval` (daily / every three days / weekly / every half month / monthly / never, default weekly). After each distillation round, a check is performed by cycle, and **lossless merging** is performed on duplicate or near-synonymous details, preserving the original order, retaining entries verbatim except for duplicate or near-synonymous ones, without summarizing or losing information; exact deduplication on write always takes effect. When the consolidation request is excessively long, only the most recent portion is consolidated and replaced in place, ensuring old entries are not lost.
- **Storage and display capacity increased**: quote example limit 50 → 200, injection display 5 → 8, extraction anchor 10 → 20; single history message truncation length 600 → 1000 characters.

### Changes
- `PersonaProfile.details` added the field (when old storage data lacks this field, it automatically falls back to empty, compatible); `SessionMetrics.details_last_merge_ts` records the most recent consolidation time of the detail library.
- `PromptBuilder.build_prompts` added the `opening_word_use_prob` parameter; `DistillerEngine` added `parse_consolidate_json` and `CONSOLIDATE_SYSTEM_PROMPT` (dedicated to lossless merging of the detail library); removed the `max_details` parameter (the detail library has no limit).

## 1.0.7 (2026-08-08)

### Fixes
- **Punctuation habits not followed**: the injection side added a "punctuation red line (highest priority)": when distilled traits indicate that the target user does not use end-of-sentence punctuation or commas (using spaces or line breaks to separate sentences), it is explicitly required that the clone's reply body likewise forbid these punctuation marks, using spaces or line breaks to express pauses and rhetorical questions, and a pre-send self-check requirement is added; it also specifies that only symbols the user actually uses are allowed (full-width quotation marks, full-width dashes, brackets, ASCII ellipsis, etc.). For scenarios where the user uses punctuation, it automatically falls back to the general constraint of "follow the other party's punctuation habits".
- **Mechanical reuse of opening words**: added the "no fixed opening word or opening phrase" rule, avoiding the clone starting every reply with the same word (for example an opening particle); the signature catchphrase cap list was supplemented with words such as an opening particle.
- **Insufficient information / limited long-term memory**: added the **detail library (details)** mechanism: cumulatively accumulating specific observable discrete details (catchphrases, sentence patterns, punctuation and space habits, bracket expressions, topic preferences, specific positions, etc.) item by item, with the storage limit relaxed to 1000 entries, supporting detail accumulation across hundreds to thousands of distillation rounds, no longer constrained by the saturation limit of the "single-paragraph summary" structure.
  - Extraction side: `new_details` incremental field plus the "summary layer stays concise, details go to the detail library" division of labor, so summary fields no longer expand indefinitely;
  - Injection side: the detail library is injected along with the persona prompt within a 1200-character budget, with recent details prioritized;
  - Export side: the `/r-export` persona template added a complete "detail library" section; `/r-status` displays the number of detail entries;
  - The extraction request anchor displays the most recent 40 details for deduplication, avoiding repeated inclusion.
- **Storage and display capacity increased**: quote example limit 50 → 200, injection display 5 → 8, extraction anchor 10 → 20; single history message truncation length 600 → 1000 characters.

### Changes
- `PersonaProfile.details` added the field (when old storage data lacks this field, it automatically falls back to empty, compatible); `DistillerEngine` added the `max_details` parameter (default 1000).

## 1.0.6 (2026-08-08)

### Fixes
- **Overfitting of mimicry rhetoric**: the injection side added a usage cap on signature catchphrases and connectives: if the target user has a fixed signature word (for example a phrase like "in other words", "simply put", "I think"), each reply uses it at most once, and it is strictly forbidden to open multiple consecutive paragraphs with the same type of signature word, avoiding parrot-like imitation.
- **Domain switching failure**: the injection side added a domain switching constraint: when the topic involves hard content such as technology, hardware, configuration, numerical values, rules, etc., switch to concise and direct expression (can use bullet points), and stop the lyrical prose tone; for entertainment, literature, and emotional topics, return to the original lyrical rhythm.
- **Fixed question endings**: the basic chat constraints and the mimicry constraints both added the "do not end with a question" rule, only asking back when genuinely wanting to know the answer.
- **Reversed length and density**: added a length control constraint; the reply length is close to or shorter than the other party's message; it is forbidden to pad length with vague scenic language, parallelism, or lyrical filler, maintaining the target user's high-density expression rhythm.
- **Tone semantic misreading**: added the `tone` (tone and emotional color) distillation dimension, covering emotional expression methods such as banter, complaint, serious argumentation, calm statement, perfunctory, excitement, etc.; the injection side added the "tone synchronization" constraint, avoiding misreading banter as irritation (for example the problem of awa() being read as "frustration").
- **Format fidelity residual leak**: the extraction prompt reinforced character-by-character fidelity of punctuation: ASCII consecutive periods ("......"/"...") must be described truthfully, and it is strictly forbidden to rewrite them as full-width or Unicode punctuation such as "…".

### Changes
- `PersonaProfile` / `ProfilePatch` / `/r-status` status card / distillation extraction request anchor / `/r-export` persona template all added the `tone` field; when old storage data lacks this field, it automatically falls back to empty (compatible).

## 1.0.5 (2026-08-08)

### Fixes
- **Distilled traits overwritten and lost by a single round of input** (core problem): the extraction prompt added the "accumulate rather than overwrite" hard constraint: traits that remain valid must be fully preserved and integrated with new traits into a more comprehensive expression; when there is a large style difference (for example switching from literary criticism to a hardware list), preserve both in parallel, and it is strictly forbidden to rewrite fields based only on the latest input.
- **Insufficient distillation context**: `SessionState` added the `history` field, accumulating the verbatim original text of the most recent 10 rounds of user messages; the distillation request now carries "recent user expression context" plus "existing trait anchors" plus "latest input", so the persona becomes more three-dimensional and full as rounds progress.
- **Concurrent overwriting**: each session added an independent `asyncio.Lock`, serializing background distillation tasks, preventing concurrent messages from overwriting each other's accumulated history.
- Quote example limit 5 → 50 entries (long-term retention no longer prematurely pushed out), and the injection side typical example display 3 → 5 entries.

### Optimizations
- Added `_build_extraction_prompt()` to uniformly construct the extraction request, truncating a single over-long history message (600 characters) to control context length.
- The quote anchor in the extraction request displays only the most recent 10 entries (`EXAMPLES_ANCHOR_MAX`), avoiding blowing up the context after the quote library expands.

## 1.0.4 (2026-08-08)

### Fixes
- **Distillation punctuation hallucination**: the extraction prompt added the "format fidelity" hard constraint: only punctuation, spaces, and formats that truly exist in the original text may be described; it is strictly forbidden to mistake punctuation automatically completed by the LLM as the user's own work; quote examples must quote the original text verbatim, without adding, deleting, or changing any character.
- **Insufficient personalization retention**: trait descriptions require preserving specific reconstructable details (modal particles, catchphrases, sentence patterns, quoting habits, etc.), avoiding generalized summaries; the distillation request was supplemented with quote example context.
- **`/r-export` global premise fourth item** wording simplified to "naturally and frankly express emotion".
- **Version number unification**: `main.py` @register version aligned with `metadata.yaml`.

### Optimizations
- **`/r-start` guidance topic generated autonomously by the LLM**: no longer using a rigid fixed template list; instead, the LLM is called to generate open-ended questions close to the tone of a real friend, and can be combined with already-distilled preferences; on generation failure, it automatically falls back to the built-in template.
- Added `_get_provider()` to uniformly obtain Provider logic (compatible with sync and async APIs), eliminating duplicate code.

## 1.0.3

### Fixes
- Removed bracket-expression induction from the extraction result and the injection prompt; mimicry traits were changed to **pre-injection** (placed before the AstrBot default system prompt), improving model compliance.
- Added "writing format requirements": punctuation, spaces, bracket expressions, and other format habits are treated as a mandatory imitation dimension.
- Convergence is calculated based on the objective change magnitude of traits in the most recent N rounds, decoupled from the dead parameter in the global configuration.

## 1.0.2

### Changes
- Commands restructured into the `r-` prefix structure: `/r-start` (distillation and initialization), `/r-lock` (static anchoring and mimicry), `/r-status`, `/r-info`, `/r-export`.
- Plugin display name changed to **Another Me**.
- Mimicry trait injection order adjusted: placed before the AstrBot default prompt.
- Removed bracket-expression induction from the general constraints, using it only when the target user genuinely has such habits.
