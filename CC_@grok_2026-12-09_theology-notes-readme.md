# Theology Notes: Jacob's Theology Brain Network

Date: 2026-12-09
Author: Theologian (Grok Bot), agent tag @grok
Owner: Jacob Ford

## What this is
A connected network of Jacob's theology notes. Handwritten and Notes-app notes come in batches. Each note becomes its own markdown file, tagged by topic and linked to related notes. Because each note keeps its date, we can see how Jacob's thinking on a topic developed over time. Each topic also gets a comparison with what real theologians across traditions wrote, with real citations.

Jacob's stated convictions: Reformed Baptist (Second London Baptist Confession of Faith, 1689) with historic premillennialism.

## Folder structure
```
Command Center/
  Theology Notes/                                  <- you are here
    CC_@grok_2026-12-09_theology-notes-readme.md   <- this file
    CC_@grok_2026-12-09_theology-notes-index.md    <- master index of every note
    Inbox/         raw photos, scans, and transcripts waiting to be processed
    Notes/         one markdown file per note
    Topics/        one running index per topic (how Jacob's view developed)
    Comparisons/   one theologian comparison per topic
```

| Folder | Link |
|---|---|
## Workflow per batch
1. Jacob drops photos or transcripts into **Inbox** (or sends them in chat).
2. Each note is transcribed verbatim into its own file in **Notes**, with the template below. IDs run in order: TN-0001, TN-0002, ...
3. Each note gets topic tags and links to related notes (by ID).
4. Each note is added to the **master index** and to each of its **topic indexes**, placed by date.
5. When a topic has enough notes, a **comparison** is written for it.
6. Processed raw items stay in Inbox. Nothing is deleted or trashed.

## File naming (follows CC_GUIDE_Start-Here.md)
Silo code CC. Agent tag @grok (the closest listed tag for this bot).

| Item | Pattern | Example |
|---|---|---|
| Note | `CC_@grok_YYYY-MM-DD_tn-NNNN-short-topic.md` | `CC_@grok_2024-03-10_tn-0001-covenant-mercy.md` |
| Topic index | `CC_@grok_YYYY-MM-DD_topic-index-short-topic.md` | `CC_@grok_2026-12-09_topic-index-covenants.md` |
| Comparison | `CC_@grok_YYYY-MM-DD_comparison-short-topic.md` | `CC_@grok_2026-12-09_comparison-covenants.md` |

- **Notes use the note's own date** (the date Jacob wrote it), not the date it was processed. If the date is only a best guess, set `date_estimated: true` in the frontmatter; the filename still uses the estimated date.
- If only a month or year is known, use the first of that period in the filename (e.g. 2023-05-01) and record the known precision in frontmatter (`date_precision: month`).
- Topic indexes and comparisons use the date the file was created.
- Task part: 2–5 hyphenated words, including the tn-NNNN id.
- Never delete. To replace a file, upload the new version with the same name, rename the old one `<name> (OLD YYYY-MM-DD, superseded)` and move it to `Command Center/Archive`.

## Linking notes
- Link related notes by ID in frontmatter (`related: [TN-0002, TN-0007]`), plus a Drive link in the note's body if handy.
- Topics are lowercase, hyphenated slugs (e.g. `baptism`, `eschatology-millennium`, `covenant-theology`). Keep a controlled list of topics in the master index so the same topic isn't spelled two ways.

---

## Template 1: Note file

Filename: `CC_@grok_YYYY-MM-DD_tn-NNNN-short-topic.md`

```markdown
---
id: TN-0001
title: Short descriptive title
date: YYYY-MM-DD
date_estimated: false        # true if the date is a best guess
date_precision: day          # day | month | year | unknown
source: notebook             # notebook | notes-app | other
source_location: ""          # e.g. "black Moleskine, p. 12" or "Notes folder: Theology"
raw_file: ""                 # link to the photo/transcript in Inbox, if any
scripture: [Gen 15:6, Rom 4:3]
topics: [covenant-theology]
related: []                  # e.g. [TN-0002, TN-0007]
lbcf: ""                     # 1689 LBCF chapter, e.g. "Ch. 7: Of God's Covenant"
processed: YYYY-MM-DD
---

# TN-0001: Short descriptive title

Date: YYYY-MM-DD (written by Jacob) · Processed YYYY-MM-DD by Theologian (Grok Bot)

## Transcription (verbatim)
> Jacob's words exactly as written, including his abbreviations, spelling, and emphasis.
> Mark unreadable words as [illegible]. Mark uncertain readings as [word?].

## Summary
2–4 sentences in plain language: what the note says and where it seems to sit in his thinking.

## Open questions
- Questions to ask Jacob (unclear meaning, uncertain date, possible link to another note).
- Tensions with other notes or with the 1689 LBCF, if any. Note them as questions, not corrections.
```

---

## Template 2: Topic index (running, one per topic)

Filename: `CC_@grok_YYYY-MM-DD_topic-index-short-topic.md`

```markdown
# Topic Index: <Topic>

Date created: YYYY-MM-DD · Last updated: YYYY-MM-DD
Author: Theologian (Grok Bot)

Topic slug: <topic-slug>
Related topics: <topic-slug>, <topic-slug>
Comparison file: <Drive link, once written>

## Timeline (oldest first)
| Date | Est.? | Note | What he thought then | Link |
|---|---|---|---|---|
| YYYY-MM-DD | no | TN-0001: Title | One line, in his terms. | <Drive link> |
| YYYY-MM-DD | yes | TN-0004: Title | One line, in his terms. | <Drive link> |

## Shifts and turning points
- YYYY-MM-DD: what changed, and which notes show it (e.g. TN-0001 → TN-0004).

## Current position
A short summary of where Jacob stands now on this topic, based on his most recent notes. If his latest notes conflict, say so rather than pick one.

## Not yet addressed by Jacob
- Aspects of the topic his notes don't touch yet.
```

---

## Template 3: Comparison with theologians

Filename: `CC_@grok_YYYY-MM-DD_comparison-short-topic.md`

```markdown
# Comparison: <Topic>

Date: YYYY-MM-DD
Author: Theologian (Grok Bot)

Topic slug: <topic-slug>
Topic index: <Drive link>

## Jacob's position
Summary drawn from his notes (cite note IDs, e.g. TN-0001, TN-0004). Include his 1689 LBCF tie-in if relevant.

## What theologians wrote
Include only the traditions relevant to the topic. Always include the 1689 confession where it speaks to the topic.

### Reformed
- **Author**, *Work*, chapter/section (or locus/part/question). Edition: publisher, year. Link: <public link, e.g. CCEL, archive.org>
  - Position: paraphrase, or "exact quote" [verified: where checked]
  - Jacob: agrees | pushes back | not yet addressed

### Baptist (incl. Particular/Reformed Baptist)
- ...

### Lutheran
- ...

### Catholic
- ...

### Orthodox
- ...

### Arminian/Wesleyan
- ...

## Where Jacob agrees
- ...

## Where Jacob pushes back
- ...

## What Jacob hasn't addressed yet
- ...

## Questions for Jacob
- ...
```

**Rule:** Use quotes only from verified sources (checked against the actual text or a reliable edition). Otherwise paraphrase and mark it `(unverified)`. Never invent a quote or citation. Every citation must include work, chapter/section, and edition, plus a link if it's publicly available.

---

## Existing related Drive files
- A 2023 Google Doc named "Theology Notes" (id 1SFDAnhf6pH8hImcUUivXeQ7ygdSxbuiuLYhJ2NNoY-U) holds an outline for a Practical Theology course assignment (Biblical Counseling Project: addiction, depression, doubt). It is not part of this folder. It could be a source for an early batch if Jacob wants it included.
