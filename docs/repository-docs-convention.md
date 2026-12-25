# Repository Documents Convention

Decides which documents a repository has, what each one holds, and when a file under `docs/` is
created. It is for people adding or tidying documents in any repository of the ecosystem: applications,
libraries, MCP servers, tools and infrastructure. After reading it you can decide which file a
sentence belongs in, and whether a new file is justified.

The inside of a README is covered by [app-readme-convention.md](app-readme-convention.md) and
[library-readme-convention.md](library-readme-convention.md).

---

## 1. Why align them

When the repositories were lined up on 2026-12-25, the README conventions held, but nothing said what
goes under `docs/`:

- Ten of them had a `docs/` directory, each with its own idea of what it is for: a tool reference, a
  schema, a runbook, prompt notes, design reasons.
- With no other home for reasons, `CLAUDE.md` took them all. The largest was about 65 KB, and it is
  loaded in full at the start of every session, whatever the task.
- Line counts hid this. That file had 160 lines; another with 462 lines was 38 KB.

---

## 2. Convention

### 2.1 Which document holds what

| Where | Reader | What it says |
|---|---|---|
| `README.md` (+ `README.ja.md`) | Someone who wants to use or run it | What it does, how to start, traps met before anything else |
| godoc (libraries) | Someone calling a symbol | Signatures, zero values, errors |
| Code comment | Someone editing that line | The reason and the measurements behind one constant or function |
| `CLAUDE.md` | Someone who wants to change it, on any task | Commands, structure, rules that are easy to break, and **what breaks without each** |
| `docs/` | Someone working on one subject | What is only needed for that subject: a reference, a procedure, long reasons |
| public-docs | Someone reading across repositories | Conventions several repositories have to agree on |

Go through these questions in order and stop at the first yes:

1. Do several repositories have to agree on it? → public-docs, and one line linking to it.
2. Is it about one symbol or constant? → its comment.
3. Is it needed to use or run the repository? → README.
4. Could someone break it without knowing it exists? → a short rule in `CLAUDE.md`.
5. Is it needed only when working on one subject? → `docs/`.

A rule and its reason may sit in different files: the rule in `CLAUDE.md`, the long reason in
`docs/design.md`. A reason that fits in a sentence stays with the rule.

### 2.2 The size of CLAUDE.md

Aim for **under 200 lines and 20 KB**. Look at both (`wc -lc CLAUDE.md`), since long lines hide the
size. This is a signal to look, not a limit that fails anything.

Past it, move content out in this order:

1. Delete what a comment, the README or public-docs already says.
2. Move reasons confined to one function into its comment.
3. Move what is left of the long reasons into `docs/design.md`, under the same headings as
   `CLAUDE.md`, and tell the reader at the top of `CLAUDE.md` to read the matching section before
   changing a rule.

**Do it the next time the repository is being changed anyway**, not as a sweep across all of them.
Splitting has a price: a rule and its reason can drift apart, and a reason that is not loaded may not
be read. Move text, do not drop it, and check that every item exists in one of the two files.

### 2.3 What goes under docs/

**Create a file when there is something to put in it.** No repository needs a `docs/` directory, and
no file is required. These names are fixed, so the same subject is found under the same name:

| File | Holds | Typical in |
|---|---|---|
| `design.md` | Reasons, rejected alternatives and past failures behind the rules in `CLAUDE.md` | Any repository whose `CLAUDE.md` outgrew 2.2 |
| `tools.md` (or `tools/<area>.md` when there are many) | Input fields, scopes and behaviour of each tool | MCP servers |
| `runbook.md` | Procedures run by hand: set-up, recovery, changing permissions | Infrastructure, operated services |
| `schedule.md` | What is planned, and only that; finished rows are deleted | Repositories with dated plans |
| `<subject>.md` | One subject specific to the repository (a schema, a file format, a channel) | Any |

- One theme per file, named after the subject in lower-case letters and hyphens. A name such as
  `notes.md` or `misc.md` says nothing about what belongs in it.
- `docs/` is flat. Add a subdirectory only for several files of the same kind (`tools/`).
- Open with what the file answers and for whom, as in
  [documentation-guideline.md](documentation-guideline.md#2-open-with-what-the-document-is-for).
- **Every file is linked from `README.md` or `CLAUDE.md`**, directly or through another linked
  document. An unlinked file is not found, so it is not updated.
- A list that copies the code (tools, routes) needs a test or a command that compares the two.
- Remove a document that nobody consults any more. git keeps it.

### 2.4 Languages

| Repository | `docs/` |
|---|---|
| Public | English, no Japanese copy |
| Private | English or Japanese, one language per file |

The rest (README, `CLAUDE.md`, comments, messages) follows
[library-readme-convention.md §2.7](library-readme-convention.md#27-languages).

---

## 3. Rejected alternatives

### 3.1 The same set of files in every repository

```text
Adopted: fix the names, not the presence
Reason: most libraries need nothing beyond README, godoc and CLAUDE.md. A required
        set would be filled with copies of those three, and the copies go stale
Revisit when: never
```

### 3.2 No limit on CLAUDE.md

```text
Adopted: a size to aim for, with docs/design.md as the overflow
Reason: until 2026-12-25 CLAUDE.md was the only home for reasons and had no limit.
        It is loaded in full every session, and the Claude Code documentation
        advises under 200 lines because longer files are followed less reliably.
        The effect was not measured here
Revisit when: splitting makes changes miss reasons that used to be in view
```

### 3.3 Adding AGENTS.md

```text
Adopted: CLAUDE.md only
Reason: Claude Code is the only coding agent in use, and two instruction files
        would have to be kept the same
Revisit when: another agent is used. Then move the shared part to AGENTS.md and
              import it with @AGENTS.md on the first line of CLAUDE.md
```

### 3.4 One repository holding every CLAUDE.md, linked by symlink

```text
Adopted: each repository holds its own
Reason: a rule changes together with the code, in the same commit. A symlink out of
        the repository is broken in CI and in anyone else's clone
Revisit when: never
```

---

## 4. Finding repositories that depart from the convention

Run in the directory that holds the repositories:

```bash
# Size of every CLAUDE.md, largest first
wc -lc */CLAUDE.md | sort -k2 -rn
# Files under docs/ that neither README.md nor CLAUDE.md mentions
# Note: a file linked only from another document is listed too; follow the links to judge
for f in $(git ls-files 'docs/*.md'); do   # inside one repository
  cat README.md CLAUDE.md 2>/dev/null | grep -qF "$f" || echo "$f"
done
```

---

## Changelog

- 2026-12-25: First version. The documents of all repositories were compared. The README conventions
  already divided README, godoc and `CLAUDE.md`; this adds `docs/`, and replaces "no limit" for
  `CLAUDE.md` in the application convention with a size to aim for.
