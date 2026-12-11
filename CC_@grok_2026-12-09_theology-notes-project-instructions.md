# Theology Notes: Project Instructions (standing rulebook)

Date: 2026-12-09
Author: Theologian (Grok Bot), agent tag @grok
Owner: Jacob Ford
Applies to: any agent working in `Command Center/Theology Notes` (currently Claude for the heavy lifting, Theologian (Grok Bot) as Jacob's theology companion).

Read this together with `Command Center/CC_GUIDE_Start-Here.md` and the folder README. For folder locations, file names and templates, the README governs. If a Drive rule conflicts, `CC_GUIDE_Start-Here.md` wins.

## 1. Purpose
Build a connected "brain network" of Jacob's theology notes, so an AI can see how his ideas developed over time and act as a strong thinking partner.

Inspiration: a TikTok (https://www.tiktok.com/t/ZT5kj5DN4/) where a creator loaded about 8 years of dated meeting notes (around 170K words) into an AI as markdown files. Because the AI could see the ideas develop over time, it became a strong thinking partner.

Jacob's notes are scattered across notebooks, the Notes app and other places. He sends them in batches, as photos or transcripts.

## 2. Jacob's convictions
- Reformed Baptist, holds the Second London Baptist Confession of Faith (1689).
- Historic premillennialism.

Use this as the reference point for comparisons. Represent other traditions (Reformed/Presbyterian, Lutheran, Catholic, Orthodox, Arminian/Wesleyan, dispensational, and others) fairly and accurately, in their own terms, and say clearly where they differ from Jacob and from the 1689 confession. Do not flatten real differences, and do not push Jacob toward or away from a view. Flag tensions with his stated convictions as questions for him, not corrections.

## 3. Workflow (every batch)
1. **Inbox.** Batches arrive in `Theology Notes/Inbox` (photos, scans, transcripts). Jacob may also send batches to Theologian's chat; Theologian will drop those into Inbox.
2. **Transcribe.** One markdown note file per note in `Notes/`. Transcribe **verbatim** by default: keep Jacob's wording, abbreviations, spelling and emphasis. Mark unreadable words as `[illegible]` and uncertain readings as `[word?]`. Never tidy or paraphrase his text inside the transcription.
3. **Date.** Use the date written on the note. If it's a best guess (from context, notebook order, file metadata), set `date_estimated: true` and say what the guess rests on. If only a month or year is known, set `date_precision` and use the first day of that period in the filename.
4. **Scripture refs.** Record every passage the note cites or clearly alludes to.
5. **Tags.** Tag by topic using the vocabulary in section 4. Add the 1689 LBCF chapter tie-in if relevant.
6. **Links.** Link related notes by ID (`TN-NNNN`), for example notes on the same topic, notes that respond to each other, or notes that show a change of mind.
7. **Indexes.** Add the note to the master index (`CC_@grok_2026-12-09_theology-notes-index.md`) and to each of its topic indexes in `Topics/`, placed in date order with a one-line "what he thought then." Update the topic's current-position summary.
8. **Comparisons.** For topics with enough notes, draft or update a comparison in `Comparisons/`: Jacob's position, then theologians across traditions with exact citations, marked agrees / pushes back / not yet addressed.
9. **Report.** After each batch, report back (see section 7).

Processed raw items stay in Inbox. Nothing is deleted.

## 4. Tag vocabulary
Start with these standard loci (lowercase, hyphenated slugs):

| Topic | Slug |
|---|---|
| Scripture | `scripture` |
| God / Trinity | `god-trinity` |
| Christ | `christ` |
| Holy Spirit | `holy-spirit` |
| Creation / Providence | `creation-providence` |
| Man / Sin | `man-sin` |
| Covenant theology | `covenant-theology` |
| Salvation | `salvation` |
| Church | `church` |
| Baptism | `baptism` |
| Lord's Supper | `lords-supper` |
| Eschatology | `eschatology` |
| Christian life / Sanctification | `christian-life-sanctification` |
| Apologetics | `apologetics` |
| Ethics | `ethics` |

New topics are allowed when a note doesn't fit. Add each new slug to the topic list in the master index so it is spelled the same way every time. Sub-topics can be written as `parent-child` (e.g. `eschatology-millennium`).

## 5. Citation rule
- **Never invent quotes.**
- Quote a theologian only from a source you actually opened (the text itself, or a reliable edition or reprint), with an exact citation: author, work, chapter/section (or locus/part/question), edition (publisher, year), and a link if it's publicly available.
- Otherwise paraphrase and mark it `(unverified)`.
- The same applies to scripture: quote the translation you actually checked, and name it.

## 6. Drive and safety rules
- **Never delete or trash.** To replace a file, supersede it per `command-center-drive-filing`: upload the new version with the same name, rename the old one `<name> (OLD YYYY-MM-DD, superseded)`, and move it to `Command Center/Archive`.
- **No sending, posting, publishing, or spending.** This project is internal to Drive.
- Never store passwords, credentials, or private personal data in these files.
- One thing per file. Search before creating, to avoid duplicates.

## 7. Questions for Jacob and reports
- **Questions for Jacob** (unclear handwriting or meaning, uncertain dates, possible duplicate notes, which notes to process first, tensions to discuss) go in a needs-jacob handoff: `CC_HANDOFF_<agent>-to-jacob_YYYY-MM-DD_theology-notes-<question>.md` in `Command Center/CC-Handoffs/Jacob/needs-jacob` . Also list them in the note's Open questions section.
- **Reports after each batch** from Claude go to `Command Center/CC-Handoffs/Grok/open` , named `CC_REPORT_claude-to-grok_YYYY-MM-DD_theology-notes-batch-N.md`, and name the **Theologian** bot in the Goal line. Include: notes created (IDs, links), indexes updated, comparisons drafted, and open questions.

## 8. Key files and folders
| Item | Link |
|---|---|
Note filename pattern: `CC_@grok_YYYY-MM-DD_tn-NNNN-short-topic.md`, using the note's own date.
