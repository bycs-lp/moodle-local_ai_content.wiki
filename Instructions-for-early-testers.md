# MBS-10900 — RAG developer preview

The local_ai_manager together with local_ai_content now supports a RAG system. Currently, only the block_ai_chat can now answer questions using selected Moodle activities and provided (global) documents. **Look up** retrieves relevant passages from indexed sources; **Read fully** adds the entire source text without a vector search. The chat shows links to the sources supplied to the model. This is a draft for testing, not a production rollout. 

For details (architecture, data model, flows, endpoints, setup per role) see the docs in the repositories on branch `MBS-10900-Implement_RAG`:
- `local_ai_content`: [docs/](https://github.com/bycs-lp/moodle-local_ai_content/tree/MBS-10900-Implement_RAG/docs) — `README.md` (overview and status), `architecture.md`, `usage.md`, `concept-multi-model-index.md`
- `local_ai_manager`: [docs/](https://github.com/bycs-lp/moodle-local_ai_manager/tree/MBS-10900-Implement_RAG/docs) — `admin/index_admin.md` (section "Vector stores"), `dev/purposes.md`, `dev/tools.md`

## Checkout

Use Moodle **5.3**. Check out `MBS-10900-Implement_RAG` in all four plugin repositories:

| Repository | Path |
| --- | --- |
| `bycs-lp/moodle-local_ai_manager` | `public/local/ai_manager` |
| `bycs-lp/moodle-local_ai_content` | `public/local/ai_content` |
| `bycs-lp/moodle-block_ai_chat` | `public/blocks/ai_chat` |
| `bycs-lp/moodle-block_ai_control` (installation not required, but if installed, checkout the branch) | `public/blocks/ai_control` |

AI Chat also requires `tiny_ai` (`2025071200` or newer; no RAG branch needed). Prefer a fresh test site while the upgrade path is being finalized.
Run an upgrade step (via admin interface or CLI) to create the new tables and capabilities.

**Dependencies:** `local_ai_content` requires Moodle 5.3 and the RAG version of `local_ai_manager`. `block_ai_chat` does not depend on `local_ai_content`: if it is not installed in the required version, AI Chat keeps working, just without RAG (no source picker, no retrieval).

## Initial setup

1. **Prepare a vector store.** Use PostgreSQL with the `vector` extension (pgvector), PHP `pgsql` on the Moodle host, and a DB user allowed to create tables and indexes in the target schema. Alternatively, use Qdrant with an HTTPS endpoint and an API key if required. Both backend plugins ship with AI Manager.
2. **Add a store instance.** Enable AI for the test tenant. In **AI tools -> Currently configured vector databases -> Add vector database**, select the backend. For pgvector, enter `postgresql://<host>:5432/<database>?sslmode=require` (optionally append `&schema=<schema>`) and enter the username and password separately. For Qdrant, enter the endpoint and API key. Set a collection/index prefix, save, run **Test connection**, then **Set as primary**. Model-specific collections or tables are created on first indexing; vector dimensions are inferred from the first batch.
3. **Configure tools and purposes.** Add an **OpenAI Embedding** tool with an API key and a model such as `text-embedding-3-small`. Leave the endpoint blank for standard OpenAI; Azure needs the full deployment endpoint. Assign it to **Internal purposes -> Embedding** and assign a text-generation tool to **Chat**. Use the same embedding model for basic and extended roles and across tenants sharing sources. Optionally assign a low-cost text-generation tool to **Search query generation** and a vision-capable tool to **Image to text** for file extraction.

**Local vector stores with moodle-docker:** If you use the Moodle dev docker ([moodlehq/moodle-docker](https://github.com/moodlehq/moodle-docker)), you can start both vector stores as additional containers with this [`local.yml`](https://github.com/PhMemmel/moodle-docker/blob/main-forked/local.yml) (put it next to `base.yml`; `bin/moodle-docker-compose` loads it automatically). On the host, both stores are only published on `127.0.0.1` (Qdrant runs without authentication). Values to enter as tenant manager in **Add vector database**:

| Backend | Endpoint / Database server | User name | Password / API key |
| --- | --- | --- | --- |
| PostgreSQL (pgvector) | `postgresql://pgvector:5432/vectors?sslmode=disable` | `vectors` | `vectors` |
| Qdrant | `http://qdrant:6333` | – | – (leave empty) |

After starting the containers, enable the `vector` extension in the `vectors` database before running **Test connection**.

```bash
bin/moodle-docker-compose exec pgvector psql -U vectors -d vectors -c 'CREATE EXTENSION IF NOT EXISTS vector;'
```

Both containers run without TLS and on a private Docker network, so on your test site also enable **Allow insecure (http) vector database endpoints**, remove the blocked range containing your Docker network's subnet (often, but not always, within `172.16.0.0/12`; find it with `docker network inspect <project>_default`, where `<project>` is your Compose project name) from the PostgreSQL **Blocked database hosts** and, for Qdrant, from the **cURL blocked hosts list** and add `6333` to the **cURL allowed ports list** (see Admin settings).

Further pitfalls with moodle-docker:
- **Cron:** moodle-docker does not run cron, so sources stay at **Waiting to be made searchable**. Run `bin/moodle-docker-compose exec -u www-data webserver php admin/cli/cron.php` after sharing or changing a source.
- **Poppler:** The webserver image does not contain Poppler, so PDF extraction fails if the tool has no native PDF support. Install it with `bin/moodle-docker-compose exec -u root webserver sh -c "apt-get update && apt-get install -y poppler-utils"`.

The **primary store** is the vector store Moodle indexes its own content into (activities and documents). Tenant managers set it per tenant. Site admins can instead force a global store as primary for all tenants (**Set as primary for all tenants** on a global vector database), so Moodle-internal content only ever goes to one defined vector store. Switching the primary does not migrate existing vectors: searches still use the store each source was indexed into, and reindexing moves a source to the current primary. Support for further, non-primary vector stores (e.g. externally maintained collections) is prepared, but not functional yet.

## Admin settings

- **Local vector stores without TLS (development only):** Under **Site administration -> Plugins -> Local plugins -> AI Manager -> Basic settings**, enable **Allow insecure (http) vector database endpoints** (`local_ai_manager/allowinsecurevecstore`). For local pgvector without TLS, set `sslmode=disable` explicitly, e.g. `postgresql://<db-host>:5432/vectors?sslmode=disable`. For local Qdrant without TLS, use `http://<qdrant-host>:6333`. Leave **Verify SSL certificates** enabled: it is a separate HTTPS setting and does not control PostgreSQL TLS.
- **PostgreSQL host:** PostgreSQL has its own **Blocked database hosts** list under **AI Manager -> Vector Stores -> PostgreSQL (pgvector)** (site admins only). It uses the same syntax, defaults and core checks as the cURL blocked hosts list (IPv4/IPv6 ranges, host names, wildcards), but ports are not restricted and the cURL settings do not apply. For a local database (e.g. Docker service `pgvector` in a private network or `localhost`), remove or narrow the matching entry on your test site.
- **Qdrant host and port:** Under **Site administration -> Security -> HTTP security** (`/admin/settings.php?section=httpsecurity`), check the **cURL blocked hosts list** and add Qdrant's port (e.g. `6333`, one port per line) to the **cURL allowed ports list** if needed. Loopback and private IP ranges are blocked by default. Make only the necessary exceptions on an isolated test site; do not clear the blocklist.
- **AI Content Manager -> Settings** (`/admin/settings.php?section=local_ai_content`): Set the extraction backend and prompt, document upload limit, embedding batch size (default 32), and retrieved excerpt budget (default 10,000 characters). The **Read fully** length settings are warnings, not limits. Use **Test text extraction** to check file support. The minimum similarity threshold is set per embedding model under **AI Manager -> Manage AI models**.

## Source control: availability vs. selection

1. **Availability — what AI may use.** In **Manage AI sources**, teachers with source management permissions decide which course activities and documents are available to AI. Course content is not shared automatically. Sharing a source makes it eligible for selection, but does not add it to any chat. Moodle access restrictions still apply.
2. **Selection — what this tool uses.** In the chat’s source picker, users with permission to configure sources choose a subset of the available sources and set each to **Look up** or **Read fully**. The selection belongs to the Moodle context of the chat block or activity instance and is shared across its users and conversations. Starting a new conversation does not reset it. Other frontends can use the same selection mechanism once integrated.

The source picker (paperclip button in the AI Chat header and its modal) is a reusable widget of `local_ai_content`, not part of the chat: AI Chat only renders the template `local_ai_content/source_selector` for its context and sends the selected source IDs (`getSelectedSourceIds()` of `local_ai_content/source_selector`) as request option `sourceids` to the AI Manager. Other plugins can embed the widget the same way to use RAG.

Course documents and activity sources belong to their source course. To use them, users need both access to that course and the `local/ai_content:usesource` capability there. Users who meet both requirements can add those sources to a chat in another course. Creating global documents requires `local/ai_content:managesources` at system level.

**Permission checks always apply.** Making a source available to AI never bypasses Moodle access control. Every request is checked for the requesting user, not for the teacher who shared or selected the source:
- Only sources that are currently shared are used.
- Activities: the user needs course access and `usesource` in the course, the activity must be visible to them (incl. hidden activities and availability restrictions), and they need the module's view capability where defined.
- Course documents: course access and `usesource`. Global documents: `useglobalsources` at system level.
- These checks run when the selection is saved and again on every request. Sources failing them are dropped before retrieval. The vector search is limited to the remaining source IDs, so the vector store never returns passages of content the user cannot access in Moodle right now.

| Capability | What it controls |
| --- | --- |
| `local/ai_content:managesources` | Share, manage and index course sources (editing teachers and managers by default). Managing global documents requires this capability at system level. |
| `local/ai_content:selectsources` | Change the shared selection in the chat block or activity context (editing teachers and managers by default). |
| `local/ai_content:usesource` | Use course sources, subject to normal Moodle access checks (students, teachers and managers by default). |
| `local/ai_content:useglobalsources` | Use global sources (system level; authenticated users by default). |
| `local/ai_content:testextraction` | Use the admin extraction test (system level; managers by default). |
| `local/ai_manager:manageglobalvecstores` | Manage global vector stores (system level; not granted to standard roles by default). |

## Sources and text extraction

- **Manage AI sources** lets course managers share supported activities and create, edit or delete standalone documents. A document contains either manually entered text or one uploaded file. Uploaded text is extracted when indexing runs and can then be previewed, but not edited separately from the file.
- **Global documents:** As a site admin, open **Manage AI sources** from any regular course (`/local/ai_content/manage_sources.php?courseid=<course-id>`). Under **Global documents**, click **Create document**, enter a name and either paste text or upload a file, then click **Save changes**. Users with access to global sources can select the document in other courses and download its uploaded file. It is not automatically selected in chats.
- **Supported activities:** Label/Text and media area (intro), Page (body), Book (visible chapters), Lesson (page text), File (main file), and Folder (files). Activity intros are included where present; Moodle content is converted to plain text.
- **File extraction:** TXT and CSV are read directly. Office and HTML files require a Moodle converter that supports text output. Images use **Image to text**. PDFs are sent directly if the tool supports native PDF; otherwise Poppler (`pdftoppm`) renders pages for image-to-text extraction. A text converter can be used if rendering fails and a suitable converter is available.
- **Indexing:** Cron processes queued jobs. Extracted text is split into 1,000-character chunks with 100-character overlap. The embedding tool receives batches of chunk text, not titles or citation metadata. The store saves each vector with its original text and source ID. Edited activities keep their old index until reindexed; restored sources need to be indexed again.

## What happens on a chat request

1. The browser sends the original prompt, conversation ID and selected source IDs. Moodle only uses IDs in the saved selection for that context and checks that each source is still shared, accessible to the requester and usable in its saved mode. **Read fully** sources bypass vector lookup.
2. For eligible **Look up** sources, **Search query generation** turns the latest question, the conversation history and the system instructions (admin system prompt, persona, agent instructions) into one standalone search query. The history gives references like “the second point” enough context; the instructions add materials the question does not mention: with the persona “Answer based on the competencies of the curriculum for grade 8 mathematics”, a question about linear functions is searched as something like “curriculum competencies linear functions grade 8 mathematics”, so the matching part of the curriculum is retrieved. If no usable rewrite is available, retrieval uses the previous and latest user messages (the first question as-is) and ignores the instructions. The rewrite never replaces the user’s actual chat prompt.
3. Moodle embeds the search text once, then searches the selected sources’ stores for indexes built with that model. It merges hits across stores, drops those below the model’s configured cosine-similarity threshold, and sorts the rest by descending score. Whole chunks are added in that order up to the excerpt budget (10,000 characters by default).
4. The chat model receives the original question and conversation, with full texts and retrieved excerpts added to its instructions. The links below the answer show what was supplied as context, not which passages the model actually relied on.

## Quick smoke test

Set a primary vector store for the test tenant and make **Embedding** available to both the user who indexes the Page and the user who tests the chat. Use the same embedding model for both.

Create a Page with a unique made-up fact and enable **Add an AI Chat to this course** in the course settings. In **Manage AI sources**, turn on **Available to AI**. If the Page is already shared and still needs an index, click **Make searchable**. Run cron, wait for **Searchable**, then select the Page as **Look up**. Ask for the fact and check the answer and source link.

To test query rewriting, make **Search query generation** available to the user testing the chat and ask a follow-up that refers to the previous answer. To check that the rewrite also uses system instructions, select a longer document (e.g. a curriculum) as **Look up**, set a persona such as “Answer based on the competencies of the curriculum” and ask a topic question that does not mention the curriculum. The request log for **Search query generation** shows the generated query.

To test global documents, create a plain-text global document with a different made-up fact. In another course, select it under **Global documents** in the chat source picker and try **Read fully**. Repeat with **Look up** once it is searchable.

## Planned / not implemented yet

- **Other plugin integrations:** AI Chat already sends selected sources in Chat and Agent modes. Extending RAG to other AI plugins is planned, notably the **AI questions generator** (`qbank_questiongen`), so it can generate questions from selected sources. It already shares the file extraction code, but does not yet send source selections for retrieval.
- **Retrieval and citations:** Let query generation decide whether to search at all and suggest **Read fully** for broad requests. Generating several search queries per message (e.g. one for the question, one per material required by the persona) with merged results, if one kind of source turns out to be crowded out of the excerpt budget by another. Showing only sources cited by the model is postponed; today the chat lists sources supplied to it. Hybrid keyword/vector ranking is also a later topic.
- **More sources and better excerpts:** Add more activity types (e.g. Glossary, Wiki and URL; Forum after privacy review) and structure-aware chunking with chapter/page links.
- **Structured document import:** Import pre-structured documents, for example as JSON Lines (`.jsonl`), with metadata such as title, author, source URL and license. The import should also support pre-split passages with page or section references and deep links.
- **External websites:** External websites cannot be added directly as RAG sources or crawled for indexing. Not sure if this is a feature we really want to have.
- a lot more... :)
