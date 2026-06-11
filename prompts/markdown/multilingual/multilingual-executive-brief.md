# Multilingual Executive Brief

**Category**: Multilingual
**Difficulty**: Beginner
**Estimated Tokens**: 500-800
**Version**: 1.0.0

## Description

Create a concise English executive brief from a non-English transcript without producing a full translation. Surfaces only the key decisions, action items, financial figures, and outcomes that an executive needs to act on. Designed for executives and managers who need to understand a foreign-language meeting in under two minutes of reading time.

## The Prompt

```text
I have a transcript in [SOURCE LANGUAGE] from a [meeting type]. I need an English executive brief — not a full translation. Your goal is to give me only what I need to act on.

Please produce the brief with this structure:

**1. One-Line Summary**
One sentence: what was this meeting about and what was the main outcome?

**2. Key Decisions Made**
Bulleted list. Each bullet: the decision, who made it (by speaker label or name), and whether it is final or pending approval.

**3. Action Items**
Table format: Action | Owner | Deadline | Dependencies

**4. Financial or Contractual Figures**
Any numbers that matter: budget approvals, pricing, contract values, targets, penalties. State each figure explicitly in its original currency and unit.

**5. Risks or Blockers Flagged**
Any risks, concerns, objections, or blockers that were raised, even if not fully resolved. Include who raised them.

**6. What Needs My Attention**
A direct, honest list of items that require executive input, decision, or escalation. Write this in first person — "You need to decide..." / "You should be aware..."

**Strict rules:**
- Do NOT translate the whole transcript — only extract and translate the content listed above
- If something was discussed but not resolved, say so explicitly rather than implying a decision was made
- If a figure or name was unclear in the transcript, flag it as [UNVERIFIED] rather than guessing
- Keep the entire brief under 400 words

Source language: [SOURCE LANGUAGE]
Meeting type: [e.g., client negotiation, board meeting, supplier review, HR discussion]
Your role context: [e.g., CEO reviewing a sales call, CFO reviewing a budget discussion]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the executive brief only. Do not include a full translation.
```

## Best Practices

**State your role context:** An executive brief for a CFO reviewing a budget call should surface different information than one for a Sales VP reviewing a pipeline call. Role context tells the LLM what "matters."

**Request the UNVERIFIED flag:** LLMs can hallucinate figures when translating numbers from other languages. The [UNVERIFIED] flag forces the model to acknowledge uncertainty rather than invent precise numbers.

**Keep it brief — that is the point:** If you ask for 600 words, you'll get 600 words. The 400-word cap ensures the brief remains scannable.

**Verify before acting on figures:** Any financial figure, contractual number, or date in the brief should be verified against the original transcript before being acted upon, especially for high-stakes decisions.

## Use Cases

- **C-level oversight of foreign-language operations** - CEOs or regional directors reviewing recordings from country-level meetings they couldn't attend
- **Sales leadership** - Sales VPs reviewing Spanish or French client calls made by their reps
- **Finance reviews** - CFOs reviewing foreign-language budget or vendor negotiation recordings
- **Board reporting** - Board members reviewing recordings from non-English operating company meetings
- **M&A due diligence** - Executives reviewing recordings from target company meetings in other languages

## Example Output

### Executive Brief — Supplier Negotiation Call (Dutch)

**One-Line Summary:** Quarterly review with Supplier X resulted in a conditional pricing agreement for Q3 — final sign-off required from procurement.

**Key Decisions Made:**
- Unit price held at €4.20 for Q3 (agreed by both parties, pending written confirmation) — SPEAKER_01
- Delivery schedule moved from weekly to bi-weekly to reduce logistics costs — SPEAKER_02, final
- Volume commitment of 50,000 units per quarter confirmed — both parties, final

**Action Items:**

| Action | Owner | Deadline | Dependencies |
|--------|-------|----------|--------------|
| Send written pricing confirmation | SPEAKER_01 (Supplier) | End of week | None |
| Update procurement contract addendum | Your team | Next Wednesday | Written confirmation from supplier |
| Schedule logistics review | SPEAKER_02 | Before June 15 | Bi-weekly schedule approval |

**Financial Figures:**
- Unit price: €4.20 (confirmed for Q3)
- Volume: 50,000 units/quarter
- Logistics savings estimate: [UNVERIFIED — figure mentioned but unclear]

**Risks or Blockers Flagged:**
- Supplier flagged potential raw material shortage in August — no concrete impact stated yet (SPEAKER_01)
- Your procurement lead raised concerns about the bi-weekly delivery cadence affecting production scheduling

**What Needs Your Attention:**
- You need to approve the updated contract addendum before next Wednesday
- You should follow up on the August material shortage risk — ask supplier for written contingency plan

## Advanced Techniques

**Multi-meeting comparison:** For recurring meetings (weekly reviews, monthly board calls), run this prompt on each recording and compare brief-to-brief for trend spotting:
```text
Also note: were any of today's action items carryovers from a previous meeting? (I'll provide context if needed.)
```

**Priority scoring:** Add a priority layer to the action items table:
```text
Add a Priority column to the action items table: HIGH / MEDIUM / LOW based on stated deadlines and dependencies.
```

**Escalation trigger:** Add a final section:
```text
7. Escalation Required: List any item that, if not actioned within 48 hours, creates a significant business risk.
```

## Integration Tips

**Calendar integration:** Action item deadlines can be extracted and added directly to calendar invites or project management tools.

**Executive dashboard:** In multi-market organizations, run this prompt across all weekly foreign-language recordings and aggregate briefs into a single weekly executive digest.

**Chain with terminology extraction:** If the brief contains unfamiliar terms, run Cross-Language Terminology Extraction on the same transcript to get a glossary.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
