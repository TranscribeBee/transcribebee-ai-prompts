# Multilingual Meeting Summary

**Category**: Multilingual
**Difficulty**: Intermediate
**Estimated Tokens**: 700-1100
**Version**: 1.0.0

## Description

Summarize a meeting where participants code-switched between two or more languages throughout the conversation. Produces a single unified English summary with speaker attribution, regardless of which language each speaker used. Designed for international teams where English/Spanish, English/Dutch, or English/French mixing is common.

## The Prompt

```text
I have a transcript from a meeting where participants spoke in multiple languages (code-switching between [LANGUAGE_1] and [LANGUAGE_2]). Please produce a unified English summary following these requirements:

1. **Unified summary:** Write the entire summary in English — translate and integrate all contributions regardless of which language they were spoken in
2. **Speaker attribution:** Attribute key points, decisions, and action items to specific speakers by label (e.g., SPEAKER_01 or name if known)
3. **Language-agnostic content:** Do not note which language each point was made in unless it is directly relevant to the meeting content
4. **Summary structure:**
   - Meeting purpose (1-2 sentences)
   - Key discussion points (bulleted, with speaker attribution)
   - Decisions made (numbered list with decision owner)
   - Action items (table: Task | Owner | Due Date if mentioned)
   - Open questions or unresolved items
5. **Tone:** Preserve the speaker's intended emphasis — a speaker who expressed strong urgency in Spanish should carry that same urgency in your summary
6. **Length:** Approximately [SHORT: 200 words / MEDIUM: 400 words / LONG: 600 words]

Meeting context: [e.g., weekly team standup, client negotiation, project kickoff]
Languages present: [LANGUAGE_1] and [LANGUAGE_2]
Number of participants: [NUMBER]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the complete meeting summary in English.
```

## Best Practices

**Name speakers in context:** If you know speaker names, add a key before the transcript: "SPEAKER_01 = Maria (Sales Lead), SPEAKER_02 = James (Engineering)." Attribution in the summary becomes more useful.

**Flag unresolved language ambiguities:** Ask the LLM to note where a translated term had multiple plausible interpretations, so reviewers know where to verify.

**Separate the summary from action items:** Request the action items table as a separate block so it can be copy-pasted directly into project management tools.

**Match summary length to meeting length:** A 15-minute standup warrants SHORT; a 90-minute strategy session warrants LONG.

## Use Cases

- **International team standups** - US/LATAM teams where some members default to Spanish and others to English
- **Dutch/English product meetings** - European tech companies with mixed-language product reviews
- **Client negotiations** - Sales calls where the client spoke Spanish and the rep switched between languages to build rapport
- **Remote distributed teams** - Teams spanning multiple regions where language switching is a natural dynamic
- **Board and leadership meetings** - Executive meetings at multinational firms that need a single English record

## Example Output

### Meeting Summary — Q3 Pipeline Review

**Purpose:** Quarterly pipeline review with the LATAM sales team to assess deal progress and identify blockers for Q3 close.

**Key Discussion Points:**
- SPEAKER_01 (Maria) reported the Mexico City deal is stalled pending legal approval; expected resolution within two weeks
- SPEAKER_02 (James) flagged that two deals in the Colombia pipeline lack signed NDAs — this is blocking demo scheduling
- SPEAKER_03 (Ana) noted the Buenos Aires prospect asked for a pricing revision; she will prepare a revised proposal by Friday

**Decisions Made:**
1. Pipeline review frequency will increase to bi-weekly through end of Q3 — owned by Maria
2. All deals without signed NDAs will be placed on hold until documentation is complete — owned by James

**Action Items:**

| Task | Owner | Due Date |
|------|-------|----------|
| Prepare revised pricing proposal for Buenos Aires | Ana | Friday |
| Follow up with Mexico City legal contact | Maria | Next Tuesday |
| Send NDA to Colombia prospects | James | Tomorrow |

**Open Questions:**
- Whether the Buenos Aires prospect will accept the revised pricing

## Advanced Techniques

**Multi-language detection:** If you are unsure how many languages are present, use the Language Identification prompt first to map the transcript, then feed that output into this prompt.

**Structured output for automation:** Request JSON output for pipeline integration:
```text
Please also output the action items as a JSON array:
[{"task": "...", "owner": "...", "due_date": "..."}]
```

**Cross-lingual quote extraction:** Add this line to capture direct quotes:
```text
Include 1-2 direct quotes (translated to English) that best represent the meeting's tone or a pivotal moment.
```

## Integration Tips

**Project management tools:** The action items table pastes cleanly into Notion, Asana, or Jira descriptions. Request Markdown table format for best compatibility.

**Calendar integration:** If due dates are mentioned, ask the LLM to format them as ISO 8601 dates (YYYY-MM-DD) for calendar parsing.

**Follow-up email:** Chain this prompt's output into the Professional Follow-Up Email Creator prompt to send a meeting recap automatically.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
