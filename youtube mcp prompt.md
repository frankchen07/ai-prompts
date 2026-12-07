# YouTube Creator Knowledge MCP

## Product Requirements Document

**Status:** Draft / MVP
**Primary client:** ChatGPT Work
**Future clients:** Any standards-compatible MCP client
**Initial deployment:** Local / self-hosted
**Initial domain:** Product-review and recommendation YouTube creators

---

## 1. Executive Summary

YouTube Creator Knowledge MCP turns a YouTube creator's video corpus into a persistent, queryable knowledge source that AI applications can access through MCP.

A developer provides a creator's YouTube channel URL and a natural-language topic such as:

> "Espresso machines, especially reviews, comparisons, buying advice, maintenance, and long-term ownership."

The system discovers the creator's videos, obtains available transcripts, transcribes audio when necessary, processes and indexes the corpus, and exposes retrieval capabilities through MCP.

The initial use case is not simply searching YouTube.

The goal is to allow an AI model to reason across a creator's accumulated body of work and answer questions such as:

> "Based on everything this creator has published, what would they likely recommend for someone with a $1,800 budget who makes mostly milk drinks, needs fast warm-up, and doesn't want a machine that requires complicated maintenance? Give me the top 4–5 machines, ranked, and explain why."

The system should enable the model to approximate **what the creator would likely recommend today based on their published material**, while distinguishing creator-grounded inference from things the creator explicitly stated.

The MCP must never fabricate creator opinions or silently substitute general model knowledge when supporting evidence does not exist.

---

# 2. Problem

Developers who want to use a YouTube creator's body of work as context for an AI application currently face substantial manual preprocessing.

A typical workflow requires:

1. Finding relevant videos.
2. Obtaining transcripts.
3. Handling videos without accessible transcripts.
4. Cleaning transcript text.
5. Chunking or compacting it.
6. Creating embeddings.
7. Loading the resulting material into a retrieval system or model context.
8. Maintaining source URLs and timestamps.
9. Repeating the process as new videos are published.
10. Determining which pieces of a potentially large corpus should be supplied for each question.

This "ingestion tax" makes experimentation unnecessarily difficult.

Simply giving a model individual YouTube links also fails to capture the accumulated knowledge represented by years of reviews, comparisons, follow-ups, and changing opinions.

---

# 3. Product Vision

The desired experience is:

**Connect creator → process once → ask questions against their body of work.**

A developer should be able to tell an AI agent:

> "Connect this creator's YouTube channel and create a source focused on espresso machines."

After asynchronous ingestion completes, that creator can effectively function as a persistent knowledge source for the application.

The model should then be able to reason across the creator's corpus without the developer manually managing transcripts or context windows.

---

# 4. Primary User

## MVP Persona

A developer building a personal AI application who wants to use a trusted YouTube creator's published work as specialized context.

The initial user:

* is technically capable;
* is comfortable running a local service;
* understands MCP;
* values inexpensive/simple infrastructure;
* does not want to manually manage transcripts;
* wants creator-specific recommendations rather than generic web answers.

A graphical user interface is not required for MVP.

All configuration and interaction can occur through MCP tools.

---

# 5. Initial Domain

V1 will optimize for **product-review and product-recommendation creators**.

Examples include creators covering:

* espresso machines;
* cameras;
* audio equipment;
* computers;
* tools;
* appliances;
* consumer electronics;
* other products where creators build expertise through repeated reviews and comparisons.

This narrower domain allows retrieval to prioritize questions involving products, constraints, comparisons, historical reviews, and recommendations.

The underlying architecture should remain extensible to arbitrary creator knowledge bases later.

---

# 6. Primary Jobs to Be Done

### Connect a creator

When I find a creator whose judgment I trust, I want to connect their YouTube channel once so I don't have to manually process their videos.

### Establish an area of interest

When connecting a creator, I want to describe my research topic in natural language rather than manually selecting dozens of videos.

Example:

> "Espresso machines, including reviews, comparisons, workflow, maintenance, buying advice, and long-term ownership."

### Ask corpus-level questions

When making a purchasing decision, I want an AI model to reason across the creator's entire relevant body of work rather than rely on a single video.

### Receive creator-grounded recommendations

When I provide my budget and constraints, I want the model to infer what the creator would likely recommend based on their demonstrated preferences and product evaluations.

### Verify conclusions when needed

When I want evidence, I want the original video and timestamp available so I can inspect the primary source.

### Know when evidence does not exist

When the creator hasn't addressed something, I want the system to communicate that instead of filling the gap with unsupported claims.

---

# 7. Example North-Star Interaction

User:

> Based on everything James has said about espresso machines, what would he recommend for me today?
>
> Budget: $2,000
> Mostly milk drinks
> Fast warm-up is important
> I don't want complicated maintenance
> I care more about workflow than maximum manual control
>
> Give me the top 4–5 machines and rank them.

The AI queries the Creator Knowledge MCP across relevant reviews, comparisons, follow-ups, and other passages.

It may produce a recommendation based on patterns in the creator's published opinions.

The answer should distinguish between:

**Explicit evidence**

> The creator directly praised Machine A's warm-up time in a review.

and:

**Creator-grounded inference**

> The creator has repeatedly prioritized fast warm-up and straightforward workflow. Given those demonstrated preferences and their positive assessment of Machine A, it would likely fit these requirements well.

The latter is permitted even if the creator never explicitly answered the user's exact hypothetical.

The model may not invent a creator opinion that cannot be grounded in the corpus.

---

# 8. Product Principles

## 8.1 Evidence before inference

The system may enable inference from demonstrated creator preferences, but inference must ultimately be grounded in source material.

## 8.2 Never invent evidence

If sufficient creator material cannot be found, the MCP should explicitly indicate insufficient evidence.

## 8.3 Ingest broadly, scope dynamically

The system should avoid permanently deciding that a video is irrelevant simply because it falls outside the user's initial topic.

Available creator material should be broadly ingested and indexed.

Natural-language topics act primarily as **retrieval scopes**, not destructive ingestion filters.

## 8.4 Preserve provenance by default

Every indexed passage should retain enough metadata to reconstruct its source.

Provenance does not have to appear in every user-facing answer.

It must be available whenever the model or user requests the primary source.

## 8.5 Prefer simplicity over infrastructure sophistication

The MVP should minimize:

* hosted services;
* recurring fees;
* infrastructure components;
* deployment complexity.

The system should not require a GPU.

## 8.6 MCP first

No dedicated web UI is required.

The agent itself should be capable of configuring and operating the system through MCP.

---

# 9. High-Level User Flow

### Step 1 — Create source

The agent calls approximately:

`create_creator_source(channel_url, scope_description)`

Example scope:

`"Espresso machines, reviews, comparisons, maintenance and buying advice"`

The MCP returns:

* source ID;
* ingestion job ID;
* initial status.

### Step 2 — Discover corpus

The service resolves the creator/channel and discovers uploaded videos.

It obtains metadata including:

* video ID;
* title;
* description;
* publish date;
* duration;
* URL.

### Step 3 — Acquire transcripts

For each supported video:

1. Prefer an available caption/transcript source.
2. If unavailable, optionally obtain audio and perform speech-to-text transcription.
3. Preserve timestamp boundaries.
4. Discard temporary audio after transcription unless explicitly required.

### Step 4 — Process corpus

Transcript material is normalized, chunked, embedded, and stored.

### Step 5 — Report status

The agent can query ingestion progress.

Example:

> 238 videos discovered
> 184 indexed
> 31 processing
> 17 missing transcript/audio access
> 6 failed

### Step 6 — Retrieve

Once enough material is available, the model can query the source.

### Step 7 — Synthesize

The consuming model reasons over retrieved evidence to answer the user's question.

### Step 8 — Verify

If requested, the MCP returns source URLs and timestamp ranges.

---

# 10. Functional Requirements

## FR1 — Creator Connection

The system must accept at minimum:

* YouTube channel URL; or
* YouTube channel ID.

It must resolve this into a persistent creator record.

---

## FR2 — Video Discovery

The system must discover available videos associated with the channel.

For each video, store at minimum:

* video ID;
* creator/channel ID;
* title;
* description;
* publication date;
* duration where available;
* canonical YouTube URL;
* ingestion status.

---

## FR3 — Transcript Acquisition

The system must attempt to obtain timestamped transcript text.

Preferred order:

**Existing captions/transcript → audio transcription fallback → unavailable**

Transcript records should retain language metadata where available.

The pipeline should record how the transcript was obtained.

---

## FR4 — Asynchronous Ingestion

Creator ingestion must be asynchronous.

Creating a source should return quickly with a job/source identifier rather than keeping the MCP request open while an entire channel processes.

The client must be able to retrieve progress and failures.

---

## FR5 — Broad Corpus Ingestion

Where technically and legally accessible, the system should process the creator's available corpus broadly rather than permanently limiting ingestion to the original topic description.

This prevents retrieval errors caused by prematurely excluding relevant videos.

---

## FR6 — Natural-Language Scope

A source must support a natural-language retrieval scope.

Example:

> "Espresso machines, particularly reviews, comparisons, buying advice, maintenance, and ownership experience."

The scope should influence retrieval ranking/filtering without deleting unrelated indexed material.

---

## FR7 — Editable Scope

The MCP should support updating the scope without requiring retranscription or re-ingestion.

Example:

> "Expand this source to include grinders and puck preparation."

Scope changes should primarily affect retrieval behavior.

---

## FR8 — Passage-Level Retrieval

Transcripts must be divided into semantically useful passages.

Each passage must retain:

* transcript text;
* video ID;
* timestamp start;
* timestamp end;
* source URL;
* publication date;
* language;
* embedding/index representation.

---

## FR9 — Corpus-Level Retrieval

Retrieval must support questions requiring evidence across multiple videos.

The system should avoid returning only several highly similar passages from one video when the query requires a corpus-wide product comparison.

Retrieval should seek diversity across relevant:

* videos;
* dates;
* reviews;
* comparisons;
* follow-ups.

---

## FR10 — Temporal Awareness

Publication date must be available to retrieval.

For questions such as:

> "What would this creator recommend today?"

the consuming model must be able to discover newer reviews, follow-ups, corrections, and changed positions.

Newer evidence should not automatically erase older evidence, but temporal context must be available for synthesis.

---

## FR11 — Provenance

Every retrieved passage must be attributable to its original video.

At minimum:

`creator → video → timestamp → passage`

The MCP should be capable of producing a timestamped YouTube link where technically possible.

---

## FR12 — Explicit Insufficient-Evidence Signal

Retrieval must support a state indicating that the corpus does not contain sufficient evidence.

The system must distinguish:

* no meaningful evidence in the creator corpus;
* evidence exists but falls outside the current topic scope;
* evidence exists and was retrieved.

This prevents the consuming model from treating retrieval failure as creator knowledge.

---

## FR13 — Manual Refresh

The MVP must provide manual channel refresh.

A refresh should discover new or changed videos and process only material requiring ingestion where practical.

Automatic polling/scheduled synchronization is out of scope for V1.

---

## FR14 — Source Deletion

Users must be able to delete a creator source and its locally persisted derived data.

---

# 11. Proposed MCP Tool Surface

Exact naming can change during implementation.

### `create_creator_source`

Inputs:

* `channel_url` or `channel_id`
* `scope_description`

Returns:

* `source_id`
* `job_id`
* status

---

### `get_source_status`

Inputs:

* `source_id`

Returns ingestion statistics, failures, warnings, and readiness.

---

### `search_creator_videos`

Inputs may include:

* `source_id`
* `query`
* optional date constraints
* optional result count

Returns relevant videos and metadata.

Useful for broad discovery before passage retrieval.

---

### `retrieve_creator_passages`

Inputs:

* `source_id`
* `query`
* retrieval parameters

Returns relevant transcript passages with internal provenance metadata.

This is the primary evidence retrieval tool.

---

### `get_video_context`

Given a video ID, retrieves larger sections of transcript surrounding relevant passages.

This helps prevent conclusions based on decontextualized chunks.

---

### `get_primary_sources`

Returns source videos and timestamp ranges supporting a query or set of retrieved passages.

---

### `update_source_scope`

Updates the natural-language topic scope without re-ingesting the corpus.

---

### `refresh_creator_channel`

Manually discovers and processes newly available material.

---

### `delete_creator_source`

Deletes the locally persisted source and derived data.

---

# 12. Deferred MCP Capabilities

The original concept includes:

`get_video_summary`

and:

`compare_creator_positions`

These are useful but should not be required for MVP.

Summarization can initially occur in the consuming model using retrieved passages.

Cross-creator comparison becomes substantially more useful once multi-creator collections exist.

---

# 13. Proposed Architecture

```text
Creator Channel URL / ID
          │
          ▼
   YouTube Metadata Layer
          │
          ├── Channel metadata
          ├── Video discovery
          ├── Titles/descriptions
          ├── Published dates
          └── Duration
          │
          ▼
 Transcript Acquisition
          │
          ├── Existing captions
          │
          └── Audio transcription fallback
          │
          ▼
 Transcript Processing
          │
          ├── Normalize
          ├── Timestamp
          ├── Chunk
          └── Embed
          │
          ▼
 Postgres + pgvector
          │
          ├── Creators
          ├── Sources/scopes
          ├── Videos
          ├── Transcripts
          ├── Passages
          ├── Embeddings
          └── Ingestion state
          │
          ▼
     Retrieval Service
          │
          ├── Semantic retrieval
          ├── Topic scoping
          ├── Corpus diversity
          ├── Temporal metadata
          └── Provenance
          │
          ▼
       MCP Server
          │
          ▼
       ChatGPT Work
```

---

# 14. Recommended MVP Technical Approach

The implementation should intentionally avoid microservice architecture.

A reasonable local deployment is:

**Application/MCP server + Postgres/pgvector**

The application can contain:

* MCP transport;
* YouTube discovery;
* ingestion worker;
* transcript processing;
* embedding generation;
* retrieval logic.

For the personal MVP, asynchronous jobs can initially be implemented with persisted job state and an application worker rather than introducing Redis/Kafka or a dedicated workflow system.

The architecture should make those components replaceable later if hosted scale requires them.

---

# 15. Storage Model

Conceptual entities:

### Creator

Represents the YouTube channel.

### CreatorSource

Represents the developer's usable knowledge source.

Contains:

* creator reference;
* natural-language scope;
* creation time;
* refresh state.

For V1:

**one source → one creator**

The schema should not prevent future many-to-many collections.

### Video

Stores YouTube metadata and ingestion state.

### Transcript

Stores transcript-level information and acquisition method.

### Passage

Stores timestamped chunks used for retrieval.

### Embedding

Vector representation associated with a passage.

### IngestionJob

Tracks asynchronous processing state and errors.

---

# 16. Future Multi-Creator Architecture

V1 should not expose multi-creator collections as a core workflow.

However, the data model should permit a later abstraction:

```text
Collection
    │
    ├── Creator Source A
    ├── Creator Source B
    └── Creator Source C
```

This could support questions such as:

> "Across these three coffee creators, where do they agree and disagree about the best dual-boiler machine under $2,000?"

Every retrieved statement must remain attributable to its respective creator.

---

# 17. Retrieval Strategy

Pure top-K vector similarity is unlikely to be sufficient for the target use case.

A recommendation query may require evidence from dozens of videos and several products.

For example:

> "Rank the best machines for my requirements."

The system should first maximize recall across the relevant corpus and then provide the model with representative evidence.

The retrieval system should eventually consider signals including:

* semantic similarity;
* topic scope;
* publication date;
* video diversity;
* repeated product mentions;
* query constraints;
* transcript context.

V1 does **not** need a precomputed creator-opinion knowledge graph.

Product opinions and preferences can initially be synthesized by the consuming model at query time.

---

# 18. Grounding Contract

This is a critical interface between the MCP and the consuming model.

The MCP returns **evidence**, not truth about what the creator personally believes.

The consuming model may:

* summarize explicit creator statements;
* compare statements across videos;
* identify recurring demonstrated preferences;
* detect apparent changes over time;
* infer likely recommendations from supported preferences.

The consuming model must not:

* invent creator statements;
* claim the creator reviewed a product they did not review;
* silently substitute general model knowledge as creator knowledge;
* present a synthetic recommendation as an actual quote or explicit endorsement.

A synthetic conclusion should use framing equivalent to:

> "Based on the creator's published material, they would likely..."

rather than:

> "The creator says you should..."

unless an explicit statement supports the latter.

---

# 19. Primary Source Behavior

Citations do not need to clutter ordinary answers.

However, source provenance should always survive retrieval.

When the user asks:

> "Where are you getting that?"

or:

> "Show me the primary sources."

the application should be able to return:

* video title;
* creator;
* publication date;
* YouTube URL;
* relevant timestamp(s);
* supporting passage where appropriate.

---

# 20. Cost Requirements

The personal MVP should prioritize low or zero recurring cost.

### Requirements

* No GPU requirement.
* Minimize paid SaaS dependencies.
* Avoid dedicated hosted vector infrastructure.
* Avoid unnecessary infrastructure services.
* Prefer open-source/local components where sufficiently reliable.
* Permit optional API-backed transcription or embeddings when that materially simplifies the system.
* Avoid retranscribing/re-embedding unchanged videos.

The architecture should favor **boring, replaceable components** over sophisticated infrastructure.

---

# 21. Deployment Requirements

V1 should support a simple self-hosted deployment.

Target experience should eventually approach:

```bash
docker compose up
```

followed by configuring the MCP endpoint in ChatGPT Work.

Configuration may include:

* YouTube/API credentials where required;
* database configuration;
* embedding provider/model;
* transcription provider/model;
* local storage location.

A hosted API is explicitly a later-stage product.

---

# 22. Non-Functional Requirements

### Reliability

Partial ingestion failure must not invalidate an entire creator source.

### Observability

The user must be able to determine:

* how many videos were discovered;
* how many were successfully processed;
* which failed;
* why they failed.

### Idempotency

Refreshing or retrying ingestion should not create duplicate videos/passages.

### Performance

Queries against an already indexed corpus should feel interactive.

Long-running channel ingestion may take minutes or longer and therefore occurs asynchronously.

### Portability

Core ingestion and retrieval logic must not depend specifically on ChatGPT Work.

MCP is the integration boundary.

---

# 23. Out of Scope for MVP

The following should explicitly **not** block V1:

* multi-user accounts;
* billing;
* hosted SaaS infrastructure;
* automatic channel synchronization;
* graphical management UI;
* mobile application;
* multi-creator collections;
* creator-opinion knowledge graphs;
* precomputed product rankings;
* sophisticated agent orchestration;
* automatic personality cloning;
* fine-tuning a model on the creator;
* downloading/storing permanent video archives;
* automatic cross-creator consensus analysis.

---

# 24. Risks and Open Questions

### Transcript availability

Some videos may lack accessible captions or usable audio access.

**Mitigation:** transcription fallback and explicit ingestion status.

### YouTube/API limitations

Metadata access, captions, quotas, and permitted retrieval mechanisms may constrain implementation.

**Mitigation:** isolate YouTube integration behind an adapter so acquisition methods can change.

### Retrieval incompleteness

Top-K semantic search can miss important reviews and distort recommendations.

**Mitigation:** corpus-aware retrieval with video diversity and broader evidence gathering.

### Historical opinion drift

A creator may contradict their older reviews.

**Mitigation:** retain publication dates and retrieve newer follow-up material alongside original reviews.

### Unsupported inference

A model may transform weak evidence into an overly confident creator recommendation.

**Mitigation:** explicit evidence states and provenance-rich retrieval responses.

### Copyright and retention

Persisting transcript-derived material introduces considerations around creator content, platform terms, and eventual public/API distribution.

**Mitigation for MVP:** personal/self-hosted use, source deletion, temporary audio retention, and clear separation between metadata, derived indexes, and source material. Requirements should be revisited before public hosting.

---

# 25. MVP Success Criteria

The MVP succeeds when a developer can:

1. Provide a YouTube creator channel.
2. Define a topic using natural language.
3. Start asynchronous ingestion without manually downloading transcripts.
4. Have the system acquire/transcribe and index a substantial available corpus.
5. Connect the resulting source to ChatGPT Work through MCP.
6. Ask a constraint-heavy product recommendation question.
7. Retrieve evidence across multiple relevant videos.
8. Receive a model-generated recommendation grounded in the creator's accumulated published views.
9. Ask for primary sources and receive relevant videos/timestamps.
10. Receive an explicit insufficient-evidence response when the creator's corpus cannot support a conclusion.
11. Refresh the source manually when new videos appear.

### North-Star Acceptance Test

Given an established product-review creator with a substantial espresso-machine catalog:

> "I have a $2,000 budget. I mostly make milk drinks, fast warm-up is non-negotiable, maintenance needs to be straightforward, and I value workflow over maximum manual control. Based on this creator's entire relevant body of work, what 4–5 machines would they most likely recommend to me today? Rank them and explain why."

The system should enable ChatGPT to:

* identify multiple plausible products;
* synthesize evidence across multiple creator videos;
* account for newer material where opinions evolved;
* relate creator-demonstrated preferences to the user's constraints;
* distinguish explicit statements from inferred recommendations;
* avoid unsupported creator claims;
* provide primary-source videos and timestamps when requested.

**No manual transcript preparation should be required from the developer.**

---

# 26. Future Direction

Once the single-creator workflow proves useful, the architecture can evolve toward:

### Multi-creator collections

Combine several trusted creators into one research source.

### Structured product intelligence

Extract entities, products, features, pros/cons, comparisons, and creator sentiment during ingestion.

### Opinion evolution

Explicitly model how a creator's evaluation of a product changes over time.

### Cross-creator comparison

Ask where several creators agree or disagree.

### Hosted API

Expose ingestion and retrieval to external developers with authentication, quotas, tenant isolation, and billing.

### Broader creator knowledge

Generalize beyond product recommendations to educational creators, podcasts, technical channels, lectures, and other long-form knowledge sources.

The long-term product becomes a general mechanism for turning a trusted creator's published media corpus into an attributable, continuously usable knowledge source for AI applications.
