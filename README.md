# Beyond Prompts – Claude Code plugins

Plugins from the **Beyond Prompts** AI & Entrepreneurship workshop (ICEI 2026, SIT Pune).

## cbse-maths-pyq

CBSE Class 10 Maths practice for **Mathematics Standard (041)** and **Mathematics Basic (241)**, built on the 2026-27 board paper design:

- **Chapter practice:** "5 PYQ-style questions on quadratic equations"
- **Same-pattern questions:** paste a past question, get new versions that use the same method and carry the same marks
- **Full mock papers:** 38 questions, 80 marks, Sections A–E with internal choices, plus a marking scheme
- **Answer checking:** step-by-step marking like a CBSE examiner

Questions are written in the chat. Ask for a PDF to get a printable board-style paper with answers.

Every question is newly written in a pattern CBSE repeats. None are copies of real past papers. For official papers, see cbseacademic.nic.in and cbse.gov.in.

## Install (Claude Code)

```
claude plugin marketplace add DewashishCodes/beyond-prompts-plugins
claude plugin install cbse-maths-pyq@beyond-prompts-workshop
```

Or, inside a Claude Code session:

```
/plugin marketplace add DewashishCodes/beyond-prompts-plugins
/plugin install cbse-maths-pyq@beyond-prompts-workshop
```

Then ask for CBSE Maths practice in any session, or run `/cbse-maths-pyq:cbse-maths-pyq`.

To get updates later: `claude plugin marketplace update beyond-prompts-workshop`.

## Install (Claude app or website)

Download `plugins/cbse-maths-pyq/skills/cbse-maths-pyq/`, zip that folder, then upload it in **Customize → Skills → + → Create skill → Upload a skill**.

Claude accounts are for users aged 18 and over. Students should use the skill on a parent's or teacher's account, with them present.
