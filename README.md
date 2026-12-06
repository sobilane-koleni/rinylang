# Multilingual Language Learning Platform 'rainylang'

An extensible, AI-assisted language-learning workspace for building
vocabulary, learning from authentic content, practicing multiple
language skills, and tracking long-term progress.

> **Project status:** This README describes the intended product scope
> and architecture. It does not claim that all listed features are
> already implemented.

## Table of Contents

-   [Vision](#vision)
-   [Core Principles](#core-principles)
-   [30 Core Capabilities](#30-core-capabilities)
-   [Additional Capabilities](#additional-capabilities)
-   [Vocabulary Data Model](#vocabulary-data-model)
-   [Spaced Repetition](#spaced-repetition)
-   [AI Architecture](#ai-architecture)
-   [Website Learning](#website-learning)
-   [Audio and Speaking](#audio-and-speaking)
-   [Multilingual and Unicode
    Support](#multilingual-and-unicode-support)
-   [UI and UX](#ui-and-ux)
-   [Platforms and Technology](#platforms-and-technology)
-   [Architecture Guidelines](#architecture-guidelines)
-   [Offline, Sync, and Privacy](#offline-sync-and-privacy)
-   [Import, Export, and
    Interoperability](#import-export-and-interoperability)
-   [Quality and Testing](#quality-and-testing)
-   [Roadmap](#roadmap)
-   [Contributing](#contributing)
-   [License](#license)

## Vision

Create a personal, intelligent language-learning environment that helps
learners move from encountering a word or expression to understanding
it, remembering it, recognizing it in context, and using it confidently.

Learning should not be limited to isolated flashcards. Vocabulary may
come from a book, article, website, subtitle, conversation, or exercise;
it can then be enriched, connected to related words and grammar,
practiced through different activities, and scheduled for review
according to actual learner performance.

The platform should support both structured study and learning from
authentic content.

## Core Principles

1.  Learner-centered and adaptive.
2.  Context-first: preserve where each word or expression was
    encountered.
3.  Multilingual by design; no fixed language pair, alphabet, script, or
    text direction.
4.  Separate shared reference knowledge from personal learning progress.
5.  AI-assisted, but essential learning workflows should not depend on
    AI availability.
6.  Offline-first with reliable synchronization.
7.  Modular, extensible, and provider-independent.
8.  Portable learning data under the user's control.
9.  Traceable AI content with provenance, confidence, and validation.
10. Minimal, modern, responsive, and lightweight user experience.

## 30 Core Capabilities

### Vocabulary and language knowledge

1.  **Multilingual dictionary** --- Search words and expressions and
    display meanings, translations, parts of speech, pronunciation
    information, usage notes, and language metadata.

2.  **Master Vocabulary Database** --- A reusable reference database for
    lemmas, forms, definitions, translations, grammar, examples,
    pronunciation, and linguistic relationships. It is separate from
    individual learner progress.

3.  **Learned Vocabulary Database** --- A learner-specific collection
    containing learning status, familiarity, review schedule, mistakes,
    confidence, notes, and encounter history. Personal progress must not
    overwrite shared reference records.

4.  **Vocabulary and phrase collection** --- Save individual words,
    multiword expressions, idioms, phrasal verbs, and collocations
    manually or from learning activities and external content.

5.  **Context-aware meanings and translations** --- Present meanings
    appropriate to the source sentence and situation instead of assuming
    that a word has only one translation.

6.  **Linguistic Knowledge Graph** --- Connect synonyms, antonyms, word
    families, roots, derivatives, collocations, phrasal verbs, idioms,
    semantic relations, grammar patterns, topics, and contextual usage.

### Content processing and AI

7.  **Text import and processing** --- Accept pasted or imported text,
    identify its language, preserve the original, and prepare it for
    study.

8.  **Automatic vocabulary extraction and segmentation** --- Identify
    words and expressions, distinguish known and unknown vocabulary
    where possible, and let learners select items for study.

9.  **AI translation and explanation engine** --- Connect configurable
    AI services for translation, explanation, paraphrasing, grammar
    clarification, and context-sensitive support.

10. **AI-generated learning content** --- Generate examples,
    explanations, readings, dialogues, and practice material at a
    suitable level, retaining source and generation metadata.

11. **AI Content Quality Control** --- Validate translations, contextual
    meanings, parts of speech, examples, IPA/pronunciation data, grammar
    explanations, duplicates, and contradictions. Track provider/model,
    confidence, version, provenance, and review status where available.

12. **Context Memory** --- Preserve the original sentence, paragraph,
    article, website, conversation, or exercise where an item appeared,
    along with contextual meaning and encounter history.

### Learning, practice, and assessment

13. **Spaced repetition scheduler** --- Schedule vocabulary reviews
    according to learner performance using selectable algorithms.

14. **Timed practice sessions** --- Configure study sessions by
    duration, item count, goals, and review scope; provide session
    summaries.

15. **Multiple exercise types** --- Translation, multiple choice,
    matching, fill-in-the-blank, sentence completion, word ordering,
    typing, listening recognition, and contextual selection.

16. **Tests and exams** --- Create assessments from selected vocabulary,
    grammar topics, content, difficulty levels, or learning goals.

17. **Flashcard system** --- Customizable cards with prompts, answers,
    examples, optional audio, self-assessment, and review-scheduler
    integration.

18. **Reading practice** --- Present texts at different levels, enable
    contextual vocabulary lookup, track reading activity, and save
    useful expressions.

19. **Sentence construction and writing practice** --- Practice
    vocabulary in context, receive feedback, and identify recurring
    grammatical or lexical weaknesses.

20. **Listening and dictation** --- Audio-based exercises, comprehension
    questions, and dictation workflows where suitable speech and text
    resources are available.

21. **Live AI conversation** --- Practice dialogue with an AI assistant,
    receive corrections and suggestions, and save useful expressions
    from conversations.

22. **Pronunciation and speech support** --- Word and sentence audio,
    text-to-speech where available, pronunciation playback, shadowing,
    and speaking repetition.

### Discovery, personalization, and progress

23. **Language knowledge search** --- Search vocabulary, meanings,
    synonyms, antonyms, grammar, word families, collocations, phrasal
    verbs, idioms, and saved content.

24. **Adaptive Learning Engine** --- Detect strengths and weaknesses,
    estimate familiarity, prioritize items, adapt difficulty, and
    recommend useful next activities.

25. **Personalized learning paths and daily plans** --- Build plans from
    learner goals, available time, level, review backlog, and progress;
    balance vocabulary, grammar, reading, listening, writing, and
    speaking.

26. **Progress analytics and learning history** --- Track activity,
    retention, review accuracy, difficult items, study time, assessment
    results, and progress over time.

### Extensibility and integration

27. **Modular application architecture** --- Keep capabilities in
    well-defined modules that can be developed, tested, replaced, and
    extended independently.

28. **Configurable AI provider integration** --- Use a
    provider-independent gateway for compatible services and models,
    with task routing and provider replacement.

29. **Offline-first operation and synchronization** --- Support local
    learning, queue offline changes, synchronize when connected, and
    handle conflicts explicitly.

30. **Data portability and integration** --- Import/export CSV and JSON,
    provide a path toward Anki-compatible workflows, and expose
    documented APIs over time.

## Additional Capabilities

### Website Learning Library

-   Save website URLs as learning sources.
-   Extract readable page text when technically possible and permitted.
-   Convert selected content into vocabulary lists, reading lessons,
    exercises, and review material.
-   Keep source URL and relevant source text associated with extracted
    items.
-   Organize saved pages into a personal Website Learning Library.
-   Revisit saved sources and continue from previous progress.
-   Learn from multiple websites and content sources.
-   Where monitoring is supported and enabled by the user, detect
    changed or newly available content and offer it as a learning
    opportunity.
-   Respect access restrictions, website terms, and applicable copyright
    requirements. Do not imply that every website can be automatically
    extracted.

### AI Learning Assistant

-   Explain words, phrases, grammar, and sentence structure.
-   Answer questions about current reading or study material.
-   Generate examples and exercises from selected content.
-   Explain incorrect answers and suggest corrections.
-   Recommend what to study next using learning history.
-   Use the learner's selected languages, level, and context.
-   Let users save useful AI outputs as learning items.

### Review management

-   Keep item-level attempt and review history.
-   Explain why an item is scheduled for review.
-   Allow manual scheduling overrides.
-   Distinguish new, learning, reviewing, difficult, mastered, and
    suspended items.
-   Filter review queues by source, topic, language, difficulty, and
    status.

### Notifications and reminders

-   Configurable study reminders and review notifications.
-   User-adjustable or disableable reminders.
-   A missed reminder must not be treated as evidence of completed or
    failed study.

## Vocabulary Data Model

The application must separate reference language knowledge from personal
learning state.

### Master Vocabulary Database

Stores reusable language information:

-   Lemmas and surface forms
-   Language and locale identifiers
-   Definitions and contextual senses
-   Translations
-   Parts of speech and grammatical features
-   IPA and pronunciation metadata
-   Example sentences and usage notes
-   Synonyms and antonyms
-   Word families, roots, and derivatives
-   Collocations, idioms, and phrasal verbs
-   Topic and semantic relationships
-   Source and provenance
-   Validation and version metadata

### Learned Vocabulary Database

Stores learner-specific information:

-   Saved words and expressions
-   Learning status and familiarity estimate
-   First and most recent encounter
-   Source references and personal context
-   Review history and answers
-   Difficulty rating and confidence
-   Next review date and scheduling parameters
-   Personal notes, tags, and preferences
-   Mistakes and recurring weaknesses
-   Learning activity and mastery history

Multiple learners may use the same master entry while maintaining
independent learning histories. A learner's progress must never
overwrite shared reference knowledge.

### Context and provenance

Where available, retain original text or sentence, source URL/content
identifier, source and target languages, extraction or creation method,
AI provider/model, timestamps, confidence, validation status, and human
correction history.

## Spaced Repetition

Support multiple algorithms instead of hard-coding one schedule.

-   **FSRS:** preferred primary algorithm, where a suitable
    implementation is available.
-   **SM-2:** supported alternative.
-   **Leitner:** supported alternative.
-   **Fixed/custom schedule:** user-configurable intervals and rules.

A selectable fixed schedule should support:

**1, 3, 7, 14, 30, 60, and 90 days.**

These are configurable intervals, not a rule that overrides adaptive
algorithms.

Review behavior:

-   Adapt intervals based on correctness, difficulty, and learner
    feedback.
-   Store each review event and outcome.
-   Maintain per-learner, per-item scheduling state.
-   Support manual rescheduling and suspension.
-   Distinguish initial learning from long-term consolidation.
-   Provide due, overdue, new, and difficult queues.
-   Allow algorithm and parameter selection where appropriate.

## AI Architecture

AI features should be accessed through a provider-independent gateway.

### Gateway responsibilities

-   Provider and model configuration
-   Task-based model selection and routing
-   OpenAI-compatible API support where available
-   Request/response normalization
-   Token and usage tracking
-   Cost estimation and budget controls
-   Latency and error monitoring
-   Retry policies and provider fallback
-   Caching where appropriate
-   Rate-limit handling
-   Prompt and model version tracking
-   Structured output validation
-   Privacy-conscious logging

### AI task categories

Translation and contextual meaning; dictionary enrichment; grammar
explanations; vocabulary extraction; example generation; reading and
dialogue generation; exercise and exam generation; answer evaluation and
feedback; conversation practice; learning recommendations; content
validation and duplicate detection.

### Cost and usage management

Track requests, tokens, provider, model, latency, and estimated cost.
Allow budgets and usage limits, configurable threshold alerts, caching
and lower-cost model routing where appropriate, and provider selection.
Essential non-AI learning features must remain available when AI is
disabled or unavailable.

AI-generated content is fallible. It must not silently become trusted
reference data; preserve provenance and provide validation and
correction workflows.

## Website Learning

A typical workflow:

1.  The learner saves a URL.
2.  The application attempts to retrieve/import readable content through
    an allowed method.
3.  The learner reviews the extracted text.
4.  The system identifies candidate vocabulary and expressions.
5.  The learner selects items to save.
6.  Dictionary or AI services enrich selected items when requested.
7.  Source and sentence context remain attached to each item.
8.  The learner creates reading sessions, exercises, and review cards
    from saved material.

Clearly report when a page cannot be accessed, contains unsupported
content, or requires manual text import.

## Audio and Speaking

Audio support should be modular because speech services and language
coverage vary.

-   Audio pronunciation for individual words.
-   Audio playback for example sentences.
-   Text-to-speech integration where available.
-   Listening comprehension exercises.
-   Dictation and transcription practice.
-   Shadowing: listen, repeat, and compare where speech recognition is
    supported.
-   AI conversation practice.
-   Save useful expressions from conversations.
-   Playback speed controls where supported.
-   Language- and voice-aware audio selection.

Distinguish generated speech from verified human recordings. Do not
imply equal voice or speech-recognition coverage for every language.

## Multilingual and Unicode Support

This is a foundational requirement, not an optional translation feature.
The application must not be restricted to a language, alphabet, script,
character set, or text direction.

-   Unicode-first storage and processing; UTF-8 throughout.
-   Left-to-right (LTR), right-to-left (RTL), and mixed-direction
    content.
-   Correct bidirectional isolation for mixed-language sentences.
-   Script-aware font selection and rendering.
-   Correct grapheme-cluster handling; one visible character is not
    necessarily one code point.
-   Language-aware tokenization and segmentation; do not rely on
    whitespace alone.
-   Locale-aware sorting, searching, casing, and formatting.
-   Language and locale metadata for vocabulary and content.
-   Correct punctuation, numbers, symbols, diacritics, and combining
    marks.
-   Multilingual tests for input, paste, search, import/export, and UI
    layout.

Persian and English are important RTL/LTR test cases, but the
architecture must remain open to all scripts and languages.

## UI and UX

The interface should be minimal, simple, modern, lightweight, and
responsive across desktop and smaller screens. It should have clear
navigation, low visual clutter, accessible keyboard interactions where
practical, RTL/LTR layouts, and light/dark themes. Learning content and
progress should take priority over decorative dashboards and unnecessary
animation.

## Platforms and Technology

  -----------------------------------------------------------------------
  Platform                            Planned approach
  ----------------------------------- -----------------------------------
  Desktop                             Electron for Windows, macOS, and
                                      Linux

  Web                                 Browser-based application / PWA

  Mobile, initial stage               Responsive web/PWA experience

  Native mobile, future option        Evaluate Capacitor or another
                                      native wrapper if native
                                      capabilities are required
  -----------------------------------------------------------------------

Electron is the selected desktop runtime. It does not itself package
Android or iOS applications; mobile delivery is a separate platform
target.

Reuse frontend, domain logic, learning engine, and API contracts
wherever practical. Keep platform-specific functionality behind
adapters. Audit the existing repository before choosing or replacing
frameworks; preserve a maintainable existing stack. A framework
migration requires a documented technical reason and an approved plan.

## Architecture Guidelines

Start with a **modular monolith** unless measured scale or deployment
requirements justify another architecture. Avoid premature
microservices.

Suggested logical modules:

-   Vocabulary and Dictionary
-   Master Vocabulary Repository
-   Learner Vocabulary and Progress
-   Text Import and Processing
-   Website Learning Library
-   Translation and AI Gateway
-   Context Memory and Provenance
-   Linguistic Knowledge Graph
-   Learning and Recommendation Engine
-   Spaced Repetition Scheduler
-   Practice, Exercises, and Exams
-   Flashcards
-   Reading and Writing
-   Listening, Pronunciation, and Speaking
-   AI Conversation
-   Search and Grammar
-   Analytics and Reports
-   User Settings and Localization
-   Data Import, Export, and Synchronization
-   Notifications and Reminders

### Separation of concerns

-   Domain logic independent of UI components.
-   Learning algorithms independent of AI providers.
-   Database access behind repositories or data-access interfaces.
-   Platform APIs behind adapters.
-   Replaceable AI provider integrations.
-   Explicit module interfaces and documented events where appropriate.

### Data storage

Choose storage after inspecting the current project and requirements:

-   IndexedDB for browser/PWA local data.
-   SQLite or another justified local persistence solution for desktop.
-   A remote backend for account-based synchronization and shared
    services where required.
-   Versioned, tested schema migrations.
-   Never silently discard learning history during migrations.

These are architectural options, not a requirement to add every storage
system at the beginning.

## Offline, Sync, and Privacy

### Offline-first behavior

-   Access locally available vocabulary and learning content.
-   Support offline review and practice where required content is
    cached.
-   Queue local changes for later synchronization.
-   Show synchronization status.
-   Retry recoverable failures safely.
-   Preserve data if synchronization is interrupted.

### Conflict handling

Define conflict rules for concurrent edits. Avoid silently overwriting
learning history. Keep review events append-oriented where practical,
make synchronization idempotent, and retain enough metadata to diagnose
failures.

### Privacy

Explain what data is sent to external AI providers. Avoid sending
unnecessary personal learning history. Provide user control over AI
integrations and data export. Protect local databases and credentials.
Never place API keys or secrets in renderer code or public client
bundles.

## Import, Export, and Interoperability

Users should retain control of their learning data.

-   CSV import/export for suitable tabular data.
-   JSON import/export for structured records and relationships.
-   Anki-compatible workflows where feasible.
-   Documented APIs for future integrations.
-   Export vocabulary, examples, tags, source references, review
    history, and learning status where the format permits.
-   Validate and preview imports.
-   Detect duplicates and provide safe merge options.
-   Report skipped, invalid, or conflicting records.

Data portability must not depend on continued access to a particular AI
provider or hosted service.

## Quality and Testing

### Content quality

Validate translations, contextual meanings, language metadata, parts of
speech, examples, and grammar explanations. Detect likely duplicates and
contradictions. Preserve provenance, confidence, and review status for
generated content. Provide user correction and human-review workflows.

### Testing

-   Unit tests for domain logic and learning algorithms.
-   Integration tests for repositories, migrations, and AI adapters.
-   End-to-end tests for important learning workflows.
-   Offline and synchronization tests.
-   Import/export round-trip tests.
-   Electron main/preload/renderer boundary tests.
-   Security tests for IPC and external navigation.
-   Accessibility and responsive UI tests.
-   RTL, LTR, mixed-direction, Unicode, grapheme, and segmentation
    tests.
-   Performance tests using representative vocabulary sizes and content.

### Performance

Measure before optimizing. Avoid loading large vocabulary collections
unnecessarily. Use pagination, indexing, and incremental loading where
appropriate. Keep the UI responsive during imports, AI requests, and
synchronization. Use background processing for expensive tasks where
supported. Use Canvas, WebGL, or WebGPU only when a measured use case
justifies them; ordinary interface rendering should remain simple.

## Electron Security

Use secure defaults:

-   Context isolation enabled.
-   Node.js integration disabled in renderer processes.
-   Narrow preload bridge.
-   Validated and authorized IPC messages.
-   Restricted navigation and controlled external-link handling.
-   Appropriate Content Security Policy.
-   No unrestricted filesystem, shell, or process APIs exposed to
    renderer.
-   Secrets stored outside renderer-accessible code.
-   Maintained dependencies and Electron versions.
-   Tests for main/preload/renderer trust boundaries.

## Roadmap

The roadmap should be refined after a read-only audit of the existing
repository. The following phases are a proposed sequence, not a claim
that the features are already implemented.

### Phase 0 --- Repository audit and technical baseline

Inspect the codebase, framework, dependencies, data model, build
process, existing functionality, security, performance, tests, and
technical debt. Document architecture, risks, and an incremental plan
before disruptive changes.

### Phase 1 --- Core foundation

Define module boundaries and domain interfaces; language, vocabulary,
and learner models; Master/Learned Vocabulary separation; persistence
and migrations; minimal responsive multilingual UI.

### Phase 2 --- Vocabulary and content

Dictionary; vocabulary management; text import and extraction; Context
Memory; source tracking; search and tags; vocabulary relationships;
translation and AI gateway foundations.

### Phase 3 --- Learning and practice

FSRS as preferred primary option; selectable SM-2, Leitner, and
fixed/custom schedules; flashcards; timed practice; exercises; reading
and writing; assessments; learning history and analytics.

### Phase 4 --- Website and AI learning

Website Learning Library; URL-based workflows; AI explanations,
examples, and exercise generation; AI conversation; content quality
checks and provenance; usage, latency, and cost monitoring.

### Phase 5 --- Audio and advanced learning

Word and sentence audio; text-to-speech; listening and dictation;
shadowing and speech workflows where supported; adaptive recommendations
and personalized daily plans.

### Phase 6 --- Desktop, offline, and synchronization

Electron packaging; secure preload/IPC; local persistence; offline
learning; synchronization queue and conflict handling; desktop updates
and platform testing.

### Phase 7 --- Web/mobile and ecosystem

PWA installation and offline behavior; evaluate Capacitor if native
mobile capabilities are required; data portability and Anki workflows;
public API and integrations; broader language and localization coverage.

## Contributing

Contributions are welcome. Before substantial implementation:

1.  Review the existing architecture and relevant module documentation.
2.  Discuss the problem and intended behavior.
3.  Keep changes focused and compatible with module boundaries.
4.  Add or update tests, including multilingual cases where relevant.
5.  Document schema changes and provide safe migrations.
6.  Keep provider-specific assumptions out of the learning domain.
7.  Avoid destructive changes to user data.

For AI coding agents, begin with a read-only repository audit and an
evidence-based implementation plan. Do not rewrite frameworks, migrate
databases, install large dependency sets, or modify existing files
before the project owner approves the plan.

## License

The project license has not yet been selected. No license should be
assumed until the repository owner explicitly chooses and adds one.
