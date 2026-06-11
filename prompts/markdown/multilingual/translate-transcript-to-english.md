# Translate Transcript to English

**Category**: Multilingual
**Difficulty**: Beginner
**Estimated Tokens**: 600-1000
**Version**: 1.0.0

## Description

Translate a non-English transcript to English while preserving all speaker labels, timestamps, and structural formatting. Designed for real-world transcripts produced by TranscribeBee from Dutch, Spanish, French, German, or other foreign-language audio. The output is a clean English transcript that mirrors the original structure exactly, ready for further analysis or archiving.

## The Prompt

```text
I have a transcript in [SOURCE LANGUAGE] that was produced by an AI transcription service. Please translate it to English with these requirements:

1. Preserve every speaker label exactly as written (e.g., [SPEAKER_01], [SPEAKER_02], or named labels)
2. Preserve all timestamps in their original format (e.g., [00:01:23] or 00:01:23 -->)
3. Translate each utterance accurately, keeping the speaker's meaning and register (formal/informal)
4. Do not omit any utterances, even short filler responses ("yes", "okay", "right")
5. Where a word or phrase has no direct English equivalent, provide the closest translation followed by the original in parentheses — e.g., "cozy atmosphere (gezelligheid)"
6. Flag any segment where the audio quality made the original ambiguous with [UNCLEAR: best guess]
7. Output format: one utterance per line, speaker label first, timestamp second, English translation third

Source language: [SOURCE LANGUAGE]
Recording context: [e.g., internal team meeting, client call, conference presentation]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Deliver the complete translated transcript. Do not summarize or condense — translate every line.
```

## Best Practices

**Specify source language explicitly:** Even if the LLM can detect it, specifying reduces errors for closely related languages (e.g., Portuguese vs. Spanish, Norwegian vs. Danish).

**Provide recording context:** A "client negotiation" and a "casual team lunch" warrant different register choices in translation. The LLM needs this to calibrate formality.

**Use JSON format from TranscribeBee:** The JSON output includes `speaker`, `start`, and `text` fields that map cleanly onto this prompt's expected structure.

**Post-translation review:** For formal or legal use, always have a native speaker spot-check the output. LLM translation is high quality but not certified.

## Use Cases

- **Dutch/German/French meetings** - International subsidiaries recording internal meetings in the local language that HQ needs to read in English
- **Spanish-language client calls** - Bilingual service firms with English-speaking management needing to review Spanish client conversations
- **Conference and webinar recordings** - Foreign-language presentations attended by English-speaking staff
- **Research interviews** - Academic or market research interviews conducted in local languages
- **Compliance documentation** - Regulated industries requiring English-language records of foreign-language conversations
- **Cross-border legal matters** - Non-certified working translations for internal case preparation

## Example Output

```
[SPEAKER_01] [00:00:08] Good morning everyone. Today we're going to review the quarterly figures.
[SPEAKER_02] [00:00:14] Thanks. Before we start — did everyone see the report from last Friday?
[SPEAKER_01] [00:00:19] Yes, I read it this morning. A few points surprised me.
[SPEAKER_03] [00:00:24] Same here. Especially the figures for the [UNCLEAR: southern region / southern territory].
```

## Advanced Techniques

**Batch translation by section:** For long transcripts (60+ minutes), split by speaker turns and translate in chunks to avoid LLM context limits and keep output consistent.

**Preserve untranslated proper nouns:** Add this instruction to keep names, brands, and locations unchanged:
```text
Do not translate proper nouns: personal names, company names, product names, and geographic locations should remain in their original spelling.
```

**Glossary injection:** For specialized domains (legal, medical, technical), prepend a domain glossary:
```text
Use this domain-specific glossary for consistency:
- [TERM IN SOURCE LANGUAGE] = [PREFERRED ENGLISH TERM]
```

**Confidence tagging:** Request confidence indicators for ambiguous segments:
```text
For any segment where translation confidence is below 90%, append [LOW CONFIDENCE] after the utterance.
```

## Integration Tips

**Workflow integration:** Feed the translated transcript directly into any English-language TranscribeBee prompt (executive summary, action items, legal analysis) as the next step.

**Version control:** Save the original-language and English-translated transcripts side by side for audit trails.

**Automation:** In API workflows, chain translation as step 1, then pass the translated output to your analysis prompt as step 2.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
