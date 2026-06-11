# Language Identification

**Category**: Multilingual
**Difficulty**: Beginner
**Estimated Tokens**: 400-700
**Version**: 1.0.0

## Description

Identify which languages appear in a transcript, which speakers used each language, and at what approximate timestamp ranges. Produces a structured language map that serves as the foundation for translation, code-switching analysis, or routing transcripts to the correct language specialist.

## The Prompt

```text
Please analyze the following transcript and produce a language identification report. I need to know:

1. **Languages present:** List every language detected, with an estimated percentage of total transcript content
2. **Speaker-language mapping:** For each speaker label, list the primary language they used and any secondary languages
3. **Timestamp ranges:** For each language, provide the approximate time ranges where it appears (e.g., 00:00 – 04:30 primarily English, 04:31 – 07:15 primarily Spanish)
4. **Language switches:** List every point where the dominant language of the conversation changed, with the timestamp and the speaker who initiated the switch
5. **Mixed segments:** Identify any segments where a single utterance contains two languages (intra-utterance mixing)
6. **Confidence notes:** Flag any segments where language identification was uncertain, with the alternative language and reason

Output as a structured report with clear sections. Use the speaker labels exactly as they appear in the transcript.

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the complete language identification report.
```

## Best Practices

**Use SRT or JSON format:** Timestamp-keyed formats (SRT, VTT, JSON from TranscribeBee) make the timestamp ranges in the output far more precise than plain TXT.

**Run this first:** Use Language Identification as the first step before running translation, code-switching analysis, or multilingual summary prompts. The output tells you exactly which downstream prompts you need.

**Low-resource languages:** For languages with less LLM training data (e.g., Catalan, Tagalog, Welsh), append: "If you are uncertain about a language identification, list the top two possibilities with confidence percentages."

**Dialect awareness:** If regional dialects are likely (Brazilian vs. European Portuguese, Latin American vs. Castilian Spanish), add: "Note any dialectal markers that suggest a specific regional variety."

## Use Cases

- **Pre-translation triage** - Before sending a transcript to a translator, identify which languages are present and in what proportion to scope the work accurately
- **Quality assurance** - Verify that the correct language was actually spoken before processing a transcript
- **Research corpus building** - Tag multilingual recordings for linguistic research datasets
- **Call center routing** - Identify customer language from recorded interactions to route to the correct specialist
- **Compliance auditing** - Verify that required-language disclosures were actually spoken in regulated call recordings
- **Subtitling preparation** - Understand language structure before assigning subtitle tracks

## Example Output

### Language Identification Report

**Languages Detected:**
- English: ~62% of content
- Spanish: ~35% of content
- Portuguese (brief): ~3% of content

**Speaker-Language Mapping:**

| Speaker | Primary Language | Secondary Language | Notes |
|---------|-----------------|-------------------|-------|
| SPEAKER_01 | English | Spanish (occasional) | Switches to Spanish when addressing SPEAKER_03 directly |
| SPEAKER_02 | Spanish | English | Uses English for technical terms |
| SPEAKER_03 | Spanish | — | Monolingual throughout; native speaker register |
| SPEAKER_04 | English | — | Brief Portuguese phrase at 18:42 |

**Timestamp Ranges by Language:**
- 00:00 – 03:15: English dominant (SPEAKER_01 introduction)
- 03:16 – 11:40: Mixed English/Spanish (team discussion)
- 11:41 – 15:22: Spanish dominant (SPEAKER_02 and SPEAKER_03 side discussion)
- 15:23 – 22:07: English dominant (summary and action items)

**Language Switches:**
1. 03:16 — SPEAKER_02 switches from English to Spanish (first response to SPEAKER_03)
2. 11:41 — SPEAKER_01 steps back; SPEAKER_02 and SPEAKER_03 continue in Spanish
3. 15:23 — SPEAKER_01 re-engages in English to close the meeting

**Mixed-Language Utterances:**
- 07:44 SPEAKER_02: "We need to finalize the contrato de servicio before Friday" (English + Spanish within one sentence)

**Confidence Notes:**
- 03:28 SPEAKER_02: Ambiguous — could be heavily accented English or code-switch to Spanish. Marked as Spanish due to subsequent context.

## Advanced Techniques

**Quantitative analysis:** Add this line for statistical output:
```text
Also output a table showing, for each 5-minute segment of the transcript, the percentage breakdown of languages used.
```

**Dialect tagging:** For research use, request dialect markers:
```text
For each Spanish segment, note any lexical or phonological markers that suggest a specific regional variety (Mexican, Colombian, Castilian, etc.).
```

**Export for downstream processing:** Request JSON output for pipeline use:
```text
Additionally, output the speaker-language mapping as JSON: [{"speaker": "SPEAKER_01", "primary_language": "English", "secondary_languages": ["Spanish"]}]
```

## Integration Tips

**Chain to translation:** Pass Language Identification output to the Translate Transcript to English prompt to confirm source language before translating.

**Chain to code-switching analysis:** Use the language switches list as a starting index for the Code-Switching Analysis prompt.

**Documentation:** Save the language map alongside the original transcript as metadata for your archive.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
