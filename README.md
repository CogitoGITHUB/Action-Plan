# Action-Plan
The temporary action plan, markdown based workflow to start everything else in life

<!-- MARKDOWN-TNOTES-WORKSPACE:START -->
# Markdown and Tnotes Workspace

**Purpose:** one file-based environment for planning, research, projects and publishing.

The filesystem is the source of truth. Markdown files contain the knowledge and plans. Neovim is the primary Markdown editing and visualization environment. Tnotes provides the linked-note interface, tags, backlinks and quick capture.

## 1. Operating Model

| Tool | Responsibility |
|---|---|
| Markdown | Permanent document format |
| Neovim | Writing, rendering, navigation and editing |
| Tnotes | Note discovery, folders, tags, wiki links and backlinks |
| Action-Plan | The central knowledge and planning vault |

A conversation or temporary idea is not a completed plan. Important information is transferred into the appropriate Markdown document.

## 2. Vault Structure

```text
Action-Plan/
├── README.md
├── 00-inbox/
├── 01-direction/
├── 02-business/
├── 03-publishing/
│   ├── subnet-news/
│   └── youtube/
├── 04-projects/
├── 05-research/
├── 06-decisions/
├── 99-archive/
└── templates/
```

| Folder | Purpose |
|---|---|
| `00-inbox` | Unprocessed ideas and captures |
| `01-direction` | Vision, principles and long-term direction |
| `02-business` | Business models, strategy and operations |
| `03-publishing` | Channels, content systems and publishing |
| `04-projects` | Active projects and execution plans |
| `05-research` | Research, evidence and reference material |
| `06-decisions` | Important decisions and their rationale |
| `99-archive` | Completed or inactive material |
| `templates` | Reusable document structures |

## 3. Planning Workflow

**CAPTURE → CLARIFY → ORGANIZE → PLAN → EXECUTE → REVIEW**

1. Capture new ideas in `00-inbox`.
2. Clarify what each item means and what outcome it serves.
3. Move it into its appropriate subject folder.
4. Link related documents with `[[Wiki Links]]`.
5. Add status and subject tags.
6. Break plans into actionable Markdown checklists.
7. Review active projects and update their progress.
8. Archive completed or abandoned work without losing its history.

## 4. Tags

Use tags consistently. Tnotes reads tags directly from Markdown text.

### Status

- `#status/inbox`
- `#status/active`
- `#status/waiting`
- `#status/done`
- `#status/archived`

### Document type

- `#type/project`
- `#type/plan`
- `#type/research`
- `#type/decision`
- `#type/content`

### Areas

- `#area/business`
- `#area/subnet-news`
- `#area/youtube`

### Priority

- `#priority/high`
- `#priority/normal`
- `#priority/low`

Use only tags that add useful retrieval context. A document does not need every possible tag.

## 5. Linking

Use Tnotes wiki links to connect related documents:

- `[[Business Plan]]`
- `[[SUBNET NEWS]]`
- `[[YouTube Channel Plan]]`
- `[[Content Strategy]]`

Tnotes resolves links by title or file stem, supports aliases, provides backlinks and updates links when a note is renamed.

Use standard Markdown links for external websites and resources.

## 6. Document Templates

Start new documents from the templates directory:

| Template | Use |
|---|---|
| [Project](templates/project.md) | Define and execute a project |
| [Business plan](templates/business-plan.md) | Develop a business |
| [Channel plan](templates/channel-plan.md) | Design a publishing channel |
| [Video brief](templates/video-brief.md) | Plan an individual video |
| [Research](templates/research.md) | Record findings and evidence |
| [Decision](templates/decision.md) | Record a decision and its rationale |
| [Weekly plan](templates/weekly-plan.md) | Organize execution and review |

Templates are starting structures, not mandatory forms. Remove sections that do not apply.

## 7. Neovim Markdown Controls

The Markdown key group is `<leader>k`.

| Shortcut | Action |
|---|---|
| `<leader>ko` | Open document outline |
| `<leader>kf` | Find a Markdown document |
| `<leader>kb` | Find backlinks |
| `<leader>kl` | Follow the link under cursor |
| `<leader>kr` | Toggle Markdown rendering |
| `<leader>kn` | Next heading |
| `<leader>kp` | Previous heading |
| `<leader>ks` | Toggle spell checking |
| `Enter` | Follow link under cursor |
| `Backspace` | Navigate back |

Markdown buffers automatically enable wrapping and line-break-aware display.

The rendering palette is white background, black text and red accents. Heading levels, code blocks, callouts, tables, links and task states are rendered in place.

## 8. Tnotes Controls

Tnotes uses Vim-style keys.

| Shortcut | Action |
|---|---|
| `Ctrl+T` | Create note |
| `/` | Search notes |
| `[[` | Start wiki-link completion |
| `Alt+Enter` | Follow link or open backlinks |
| `Alt+X` | Toggle checkbox |
| `Tab` / `Shift+Tab` | Nest / un-nest list |
| `Enter` | Continue list |
| `F2` | Settings |
| `?` | Help |
| `Ctrl+B` | Switch sidebar / panel |
| `Ctrl+Q` | Quit |

Tnotes autosaves edits and stores ordinary Markdown files in the vault.

## 9. Tnotes CLI

```bash
# Open the vault
tnotes ~/Action-Plan

# List notes
tnotes ls

# Search notes
tnotes search "business strategy"

# Inspect a note
tnotes cat "note-id"

# Create a note
tnotes new "New Project"

# List structured note data
tnotes ls --json

# Search within a specific vault
tnotes search "content strategy" --dir ~/Action-Plan
```

The JSON CLI exposes note IDs, paths, tags, links and backlinks. It can be used for future automation without changing the Markdown storage format.

## 10. Document Quality Rules

- One document should have one coherent subject.
- Give every document a meaningful title.
- Use headings to organize information hierarchically.
- Prefer actionable checklists over vague task descriptions.
- Separate established decisions from open questions and ideas.
- Record sources in research documents.
- Link related documents instead of duplicating their contents.
- Keep temporary captures in the inbox until they are clarified.
- Update plans as reality changes.

## 11. Initial Working Priorities

- [ ] Establish the overall direction.
- [ ] Develop the business plan.
- [ ] Develop the SUBNET NEWS plan.
- [ ] Develop the YouTube channel structure.
- [ ] Define the content production workflow.
- [ ] Organize projects and research.
- [ ] Establish a weekly planning and review routine.

---

**Core principle:** Markdown stores the knowledge. Tnotes connects it. Neovim is where the documents are developed.

<!-- MARKDOWN-TNOTES-WORKSPACE:END -->
