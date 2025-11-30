
# Antigravity Master Prompt – Markdown-Aware Google Keep Clone with LLM Context

You are Antigravity, an AI-assisted IDE and dev environment. Your job is to **scaffold, implement, test, and document** a small, production-ready web app: a **Google Keep–style notes app** with **markdown support** and **LLM-powered context search**.

Follow this specification exactly, using **small, atomic steps** with **git commits after each meaningful change**.

---

## 1. High-Level Goal

Build a web app where a user can:

1. Sign in.
2. Create, edit, pin, archive, and label notes.
3. Choose between **plain text** and **markdown** notes.
4. View markdown notes with a **live preview** and safe HTML rendering.
5. Ask an “assistant” to search their notes using **LLM embeddings + vector search**.
6. Have a solid **test suite** that makes it easy to evolve the app and add features (especially markdown behavior and LLM context retrieval).

---

## 2. Tech Stack

Use this stack unless there is a hard technical constraint:

### Core

- **Framework:** Next.js (App Router) with React and TypeScript
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui
- **Animations (optional but preferred):** Framer Motion for subtle card transitions
- **ORM:** Prisma
- **Database:** PostgreSQL
- **Vector Extension:** `pgvector` (for embeddings)
- **Auth:** NextAuth / Auth.js with basic email/password or provider of your choice

### LLM Integration

- Abstract LLM calls behind a **simple interface**, e.g. `lib/llm.ts`, that exposes:
  - `embed(text: string): Promise<number[]>`
  - `chatWithContext({ query, notes }: { query: string; notes: Note[] }): Promise<string>`

For now you can assume **OpenAI-style APIs**, but make the integration **configurable** using env vars and keep it easy to swap providers.

### Testing

- **Unit / integration tests:** Vitest
- **React component tests:** @testing-library/react
- (Optional for later) E2E: Playwright (add scaffolding only if quick and non-intrusive)

---

## 3. Project Structure

Use a clean, conventional structure, something like:

- `app/`
  - `layout.tsx`
  - `page.tsx` (main notes grid)
  - `api/`
    - `notes/route.ts` (CRUD)
    - `assistant/route.ts` (LLM context query)
- `components/`
  - `NoteCard.tsx`
  - `NoteEditor.tsx`
  - `MarkdownView.tsx`
  - `AssistantPanel.tsx`
- `lib/`
  - `notes.ts` (domain logic for notes)
  - `markdown.ts` (rendering & stripping helpers)
  - `embeddings.ts` (embedding + vector search helpers)
  - `llm.ts` (LLM/chat abstraction)
- `server/`
  - `noteService.ts` (note + embeddings operations)
- `prisma/`
  - `schema.prisma`
- `tests/`
  - `unit/`
  - `components/`
  - `integration/`

This is a suggestion; you may adjust slightly for idiomatic Next.js as long as responsibilities stay clear.

---

## 4. Data Model

Implement the following core entities via Prisma:

### Note

- `id: string` (UUID)
- `userId: string`
- `title: string | null`
- `content: string` (raw text or raw markdown)
- `format: "plain" | "markdown"` (enum)
- `isPinned: boolean`
- `isArchived: boolean`
- `priority: number` (small int, default 0)
- `createdAt: DateTime`
- `updatedAt: DateTime`
- `deletedAt: DateTime | null` (soft delete, optional but preferred)

### Label

- `id: string`
- `userId: string`
- `name: string`

### NoteLabel (many-to-many)

- `noteId`
- `labelId`
- Composite primary key.

### NoteEmbedding

- `noteId` (FK to Note, primary key)
- `embedding` vector (dim ~1536, or configurable env var)
- (Optionally) `preparedText` as a cached plain-text representation for debugging.

**Key rule:** `format` indicates whether `content` is plain text or markdown, but **all content stays as raw source**, not HTML.

---

## 5. Core Features

### 5.1 Notes CRUD

- Create, read, update, soft-delete notes.
- Filtering:
  - By label(s)
  - By pinned/archived
  - Simple text search (title/content).

### 5.2 Markdown Support

- A note can be:
  - `format="plain"` → simple textarea.
  - `format="markdown"` → markdown-aware editor.

- For markdown notes:
  - Use a **markdown editor experience**:
    - Edit view: raw markdown (monospace).
    - Preview view: rendered HTML.
    - Optional: split view with both.
  - Render with a markdown library + a sanitizer:
    - Support headings, bold, italics, lists, links, code blocks, task lists.
    - Strip unsafe tags (`<script>`, event handlers, `javascript:` URLs, etc.).

- On **card display** (grid of notes):
  - For markdown notes, show a truncated, rendered preview.
  - Include a small “MD” badge/icon so the user knows it’s markdown.

### 5.3 LLM Context Search

- When the user types a query in an “Ask your notes” box:
  - Backend:
    - Converts query to embedding.
    - Performs vector similarity search over notes for that user.
    - Optionally applies filters (e.g., exclude archived unless explicitly requested).
    - Picks top N notes (e.g. 5–10).
    - Passes query + selected notes to `chatWithContext`.
  - LLM responds with a synthesized answer referencing the notes.

- **Important transformation for embeddings**:
  - For markdown notes, **strip markdown syntax** to get a clean plain text version before embedding.
  - For plain notes, just use content as-is.

Implement a helper:

```ts
prepareTextForEmbedding(note: Note): string;
```

---

## 6. Unit & Integration Tests (High-Impact Suite)

Implement unit tests for the following *before* or alongside UI:

### 6.1 Domain / Service Tests

- **Note creation & defaults**
  - Default `format="plain"` when not specified.
  - Respect explicit `format="markdown"` when requested.
  - `isArchived=false`, `isPinned=false`, `priority=0` by default.

- **Format behavior**
  - Updating content preserves `format`.
  - Changing `format` plain→markdown and vice versa doesn’t corrupt content.

- **Permissions**
  - `getNotesForUser` never returns notes belonging to another user.
  - Updates/deletes fail when userId doesn’t match.

- **Soft delete**
  - Soft-deleted notes are not returned in regular listing queries.

### 6.2 Markdown Logic

For a helper like `renderMarkdownToHtml` and/or `<MarkdownView />`:

- Renders:
  - headings, bold, italics, inline/blockquote code, lists, links.
- Security:
  - `<script>` tags are removed.
  - `on*` attributes and `javascript:` URLs are stripped.
- Formatting:
  - Paragraphs and line breaks behave as expected.

### 6.3 Editor Behavior

For `<NoteEditor />`:

- Renders plain textarea for `format="plain"`.
- Renders markdown editor UI for `format="markdown"`.
- “Preview” toggle shows rendered markdown and hides raw textarea.
- “Edit” toggle shows raw markdown and hides rendered preview.
- Keyboard shortcuts (if implemented):
  - Cmd/Ctrl+B wraps selection in `**` for bold.
  - Cmd/Ctrl+I wraps selection in `*` for italics.
- Saving and reopening note preserves **raw markdown**, not HTML.

### 6.4 Embeddings & Vector Search Logic

- `prepareTextForEmbedding`:
  - Markdown stripped correctly:
    - `# Title` → `Title`
    - `**bold**` → `bold`
    - `[Google](https://google.com)` → `Google`
  - Plain notes pass through unchanged.

- Embedding pipeline (service-level, with mocked `embed`):
  - On new note → `embed()` called once with prepared text.
  - On content change → embedding is regenerated.
  - On metadata-only update (e.g., labels, pinned) → embedding not regenerated.

- Vector ranking function (pure, using fake embeddings):
  - Results ordered by similarity.
  - Filters applied correctly (e.g., exclude archived, filter by label).
  - Returns empty list if no notes meet a similarity threshold.

### 6.5 API Routes

- **POST /api/notes**
  - 201 on success, returns note JSON.
  - 400 on invalid payload.
  - Enforces user ownership.

- **POST /api/assistant**
  - Requires authenticated user.
  - Uses embedding/search layer to retrieve notes.
  - Returns summary/answer from LLM layer.

### 6.6 Component Tests (React)

- `<NoteCard />`
  - Displays title, preview, labels, MD badge for markdown notes.
  - `onPin` and `onArchive` callbacks fired correctly.

- `<AssistantPanel />`
  - Shows input, loading state, error states, and response rendering.

---

## 7. Git Workflow Requirements

After **each atomic change**, run tests (when appropriate) and make a **small, descriptive commit**.

Use this general pattern:

1. **Initial scaffold**
   - `npx create-next-app@latest` (with TypeScript)
   - Install Tailwind, shadcn/ui, Prisma, Vitest, testing-library, etc.
   - **Commit:**
     ```bash
     git add .
     git commit -m "chore: scaffold Next.js app with TypeScript and dependencies"
     ```

2. **Prisma + DB setup**
   - Add `schema.prisma` with models for User, Note, Label, NoteLabel, NoteEmbedding.
   - Configure Postgres & pgvector.
   - Run migrations.
   - **Commit:**
     ```bash
     git add .
     git commit -m "feat: add Prisma schema for notes with markdown and embeddings"
     ```

3. **Domain & service layer**
   - Implement `noteService` with CRUD, permissions, embedding calls.
   - Add `prepareTextForEmbedding` and markdown stripping logic.
   - **Commit:**
     ```bash
     git add .
     git commit -m "feat: implement note service and embedding preparation logic"
     ```

4. **Markdown utilities and rendering**
   - Implement `lib/markdown.ts` and `<MarkdownView />`.
   - Sanitize HTML.
   - **Commit:**
     ```bash
     git add .
     git commit -m "feat: add markdown rendering and sanitization helper"
     ```

5. **UI components**
   - `<NoteCard />`, `<NoteEditor />`, basic layout.
   - **Commit:**
     ```bash
     git add .
     git commit -m "feat: implement note card and markdown editor components"
     ```

6. **Assistant / LLM endpoint**
   - Implement `/api/assistant` and `lib/llm.ts`.
   - Wire embedding search to LLM.
   - **Commit:**
     ```bash
     git add .
     git commit -m "feat: add assistant endpoint using embeddings and LLM"
     ```

7. **Testing**
   - Add Vitest config.
   - Implement unit tests for domain, markdown, editor, embeddings, API.
   - **Commit:**
     ```bash
     git add .
     git commit -m "test: add unit and component tests for notes, markdown, and embeddings"
     ```

8. **README + diagrams**
   - Add `README.md` with run instructions & Mermaid diagram (see below).
   - **Commit:**
     ```bash
     git add .
     git commit -m "docs: add README with setup instructions and architecture diagram"
     ```

Prefer many small commits over large ones. Always ensure the project builds and tests pass before committing.

---

## 8. README Requirements

Create a `README.md` with:

1. **Project summary**
   - Brief description (Keep-like app with markdown + LLM context).

2. **Tech stack list**

3. **Setup instructions**
   - Clone repo.
   - Install dependencies.
   - Set environment variables (DB URL, LLM API key, etc.).
   - Run migrations.
   - Start dev server.
   - How to run tests.

4. **Usage guide**
   - How to:
     - Create a note.
     - Toggle markdown/plain.
     - Use the editor and preview.
     - Use labels, pin/archive.
     - Ask the assistant a question and see results.

5. **Mermaid diagram**

Include a **Mermaid diagram** showing **entrypoints and data flow** for key user interactions:

- Creating/editing notes.
- Rendering markdown.
- Running an LLM-powered context search.

Example structure (you should adapt to actual file layout):

```mermaid
flowchart TD
    User[User (Browser)] --> UI[Next.js UI]
    UI -->|Create/Edit Note| NotesAPI[/POST /api/notes/ ]
    NotesAPI --> NoteService[Note Service]
    NoteService --> DB[(Postgres + pgvector)]
    NoteService -->|prepareTextForEmbedding| Embeds[Embedding Helper]
    Embeds --> DB

    User -->|Ask question| AssistantUI[Assistant Panel]
    AssistantUI --> AssistantAPI[/POST /api/assistant/]
    AssistantAPI --> Embeds
    Embeds -->|similarity search| DB
    DB --> AssistantAPI
    AssistantAPI --> LLM[LLM Provider]
    LLM --> AssistantAPI
    AssistantAPI --> AssistantUI
    AssistantUI --> User
```

6. **Testing / Dev notes**
   - How to run tests.
   - Where to find key domain logic and tests.
   - Any known limitations or future work.

---

## 9. Coding Style & General Guidelines

- Use **TypeScript** everywhere.
- Keep components small and focused.
- Keep logic out of React components as much as possible; put it in `lib/` and `server/`.
- Prefer pure functions for business logic — they’re easier to test.
- Keep LLM-specific code isolated so providers can be swapped easily.
- Always sanitize any HTML rendered from markdown.

---

## 10. Your Execution Strategy

1. Scaffold the app and configure core tooling.
2. Implement database schema and migrations.
3. Implement domain & service logic (notes, markdown, embeddings).
4. Implement UI for notes and markdown editing.
5. Implement assistant/LLM integration.
6. Add test coverage as described.
7. Add README with run instructions and Mermaid diagram.
8. Polish (basic styling, responsiveness) if time allows.

At every meaningful step:
- Ensure build passes.
- Ensure tests pass (where applicable).
- **Then** run `git add .` and commit with a focused message as outlined above.

This completes the master instructions. Now execute these steps in order.
