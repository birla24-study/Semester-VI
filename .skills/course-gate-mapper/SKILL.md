---
name: course-gate-mapper
description: >-
  Map a semester course syllabus markdown file to the bare-minimum relevant GATE
  lectures from GATE/*/*Index.md and write a ### GATE todo checklist, or fan out
  all pending courses into isolated chats. Use when asked to map GATE lectures to
  a course file, generate ### GATE todos, or process multiple courses in isolated
  conversations.
---

# Course GATE Lecture Mapper

Maps a course syllabus markdown file (e.g. `Semester-VI/CHM312/CHM312.md`) to
the **bare-minimum core lectures** in `GATE/*/*Index.md` and appends a clean
`### GATE` checklist (chapter wikilinks + lecture numbers only).

Supports two modes:
1. **Batch Fan-Out (Multiple / All Courses)** — spawns one isolated chat per
   course so the current conversation never overflows its context window.
2. **Single-Course Mapping** — reads one course file, inspects only relevant
   chapters from `GATE/` indexes, and writes `### GATE` into that file.

---

## Mode 1: Batch Fan-Out Into Isolated Chats

Use this mode when the user asks to map **all** courses or **multiple** courses
in a folder (e.g., `Semester-VI/`). Do **not** read the GATE indexes in this
coordinator chat.

1. **Discover course files** in the target folder:
   ```bash
   find <target_dir> -maxdepth 2 -name "*.md" | sort
   ```
2. **Filter pending courses**: read each short course `.md` file (or check with
   `grep -L "^### GATE"`) to find courses that contain a syllabus (`### Content`)
   and do not already have a `### GATE` section (unless the user asked to
   refresh existing ones).
3. **Spawn one isolated chat per pending course**:
   - Read the built-in `conversations` skill
     (`/home/shakya/.gemini/antigravity/builtin/skills/conversations/SKILL.md`).
   - For each pending course file `<COURSE_PATH>`, call
     `ConversationService/CreateConversation` with:
     - `projectId`: `"$ANTIGRAVITY_PROJECT_ID"` (when set in the shell)
     - `title`: `"GATE Mapping: <COURSE_CODE>"`
     - `tags`: `["course-gate-mapper"]`
     - `prompt`:
       `"Use the course-gate-mapper skill in single-course mode to map bare-minimum GATE lectures for <COURSE_PATH> and write the ### GATE checklist into that file."`
   - Note: If the terminal sandbox blocks localhost HTTP, retry only the `curl`
     calls with `BypassSandbox: true`. If `CreateConversation` is unavailable,
     fall back to launching one `invoke_subagent` (`TypeName: "self"`) per
     course with the same single-course prompt.
4. **Report** the list of created conversation IDs/titles (or subagents) and
   stop without doing the mapping work inside the coordinator chat.

---

## Mode 2: Single-Course Mapping (Low-Context Protocol)

Use this mode when mapping a single course file (or when invoked inside an
isolated chat from Mode 1).

### Step 1: Read the Course Syllabus
Read the target course `.md` file completely and extract:
- Course title & `### Learning Objectives`
- Every distinct topic/subtopic listed under `### Content`

### Step 2: Locate Candidate GATE Chapters Without Full-File Reads
1. List all index files under `<workspace>/GATE/`:
   ```bash
   find /home/shakya/Obsidian/GATE -maxdepth 2 -name "*Index*.md" | sort
   ```
2. List only the chapter headings and line numbers across all indexes:
   ```bash
   grep -n "^## " /home/shakya/Obsidian/GATE/*/*.md
   ```
3. Pick **only** the chapters whose subject directly matches topics in
   `### Content`. (Do not read unrelated subjects or chapters.)

### Step 3: Read Only Candidate Chapter Ranges
Using the line numbers from Step 2, read **only** the candidate chapters with
`read_file` (`StartLine` / `EndLine`). If a candidate chapter exceeds ~500 lines,
first list its lecture/section headers (`grep -n "^### Lecture \|^- \[ \] \*\*"`)
and read only the matching lecture ranges.

### Step 4: Filter Strictly to Bare Minimum
Include a lecture **only** if it directly teaches a core topic in the course's
`### Content`:
- **No optional/tangential lectures**: exclude background prerequisites,
  tangential enrichment, or lectures only weakly related to a syllabus phrase.
- **No duplicate coverage**: if a core chapter already covers a topic in the
  course's context, omit basic/prerequisite chapters that merely introduce the
  same concept.
- **No forced matches**: if a course (e.g., an applied biology or specialized
  elective) has no genuine coverage in `GATE/`, do **not** pad the list with
  unrelated lectures—report that no relevant GATE lectures were found.

### Step 5: Write `### GATE` Into the Course File
Append (or replace an existing `### GATE` section) at the bottom of the course
`.md` file using **only** subject headings, `**[[Chapter Name]]**` wikilinks
(matching the exact `## [[...]]` headings from the index), and `Lecture XX`
checkboxes—no topic descriptions or `(optional)` labels:

```markdown
### GATE

#### <GATE Subject, e.g., Physical Chemistry>
- [ ] **[[<Exact Chapter Name>]]**
  - [ ] Lecture 01
  - [ ] Lecture 02

#### <GATE Subject, e.g., Inorganic Chemistry>
- [ ] **[[<Exact Chapter Name>]]**
  - [ ] Lecture 01
```

If no chapters apply, do not add empty boilerplate unless requested; simply
report the lack of GATE overlap.

### Step 6: Verify & Report
1. Read back the updated `### GATE` section to verify formatting and lecture
   numbers.
2. Give a concise summary of:
   - Which chapters/lectures were added to `### GATE`.
   - Which syllabus topics in `### Content` are **not** covered in the GATE
     indexes (syllabus gaps).
