# Beyond Prompts – Claude Code plugins

Plugins from the **Beyond Prompts** AI & Entrepreneurship workshop (ICEI 2026, SIT Pune).

## Install

You need [Claude Code](https://claude.com/claude-code). Run these two commands in your terminal:

```bash
claude plugin marketplace add DewashishCodes/beyond-prompts-plugins
claude plugin install cbse-maths-pyq@beyond-prompts-workshop
```

Already inside a Claude Code session? Type these instead:

```
/plugin marketplace add DewashishCodes/beyond-prompts-plugins
/plugin install cbse-maths-pyq@beyond-prompts-workshop
```

Then start a new session and ask for CBSE Maths practice, or run:

```
/cbse-maths-pyq:cbse-maths-pyq
```

### Update

```bash
claude plugin marketplace update beyond-prompts-workshop
```

### Uninstall

```bash
claude plugin uninstall cbse-maths-pyq@beyond-prompts-workshop
```

### On the Claude website or app (no terminal)

1. Download the folder `plugins/cbse-maths-pyq/skills/cbse-maths-pyq/` and zip it.
2. In Claude, open **Settings → Capabilities** and turn on **Code execution and file creation**.
3. Go to **Customize → Skills → + → Create skill → Upload a skill**, and upload the zip.

Claude accounts are for users aged 18 and over. Students should use the skill on a parent's or teacher's account, with them present.

## cbse-maths-pyq

CBSE Class 10 Maths practice for **Mathematics Standard (041)** and **Mathematics Basic (241)**, built on the 2026-27 board paper design.

- **Chapter practice:** "5 PYQ-style questions on quadratic equations"
- **Same-pattern questions:** paste a past question and get new versions that use the same method and carry the same marks
- **Full mock papers:** 38 questions, 80 marks, Sections A–E with internal choices, plus a marking scheme
- **Answer checking:** step-by-step marking like a CBSE examiner

Questions are written in the chat. Ask for a PDF to get a printable board-style paper with answers.

Every question is newly written in a pattern CBSE repeats. None are copies of real past papers. For official papers, see cbseacademic.nic.in and cbse.gov.in.

### Try asking

- "Make me 5 PYQ-style questions on heights and distances"
- "Give me a question like the train speed problem but different"
- "Make a full Maths Basic mock paper as a PDF"
- "Check my answer to this question: …"
