# Multilingual Transcript Cleanup

**Category**: Multilingual
**Difficulty**: Intermediate
**Estimated Tokens**: 700-1100
**Version**: 1.0.0

## Description

Fix AI transcription errors that are specific to non-English audio: missed accent marks, homophone confusions in the source language, proper noun misspellings, and language-boundary artifacts where the transcription engine mis-identified a word at the switch point between two languages. The LLM reasons about each correction using language context rather than generic spell-checking.

## The Prompt

```text
I have an AI-generated transcript in [LANGUAGE(S)] that contains common errors from speech-to-text processing of non-English audio. Please clean up the transcript using language-aware correction.

**Apply these corrections:**

1. **Accent and diacritic restoration**
   Replace incorrectly stripped accents and diacritics. Examples: "senor" → "señor", "francais" → "français", "Munchen" → "München", "resume" → "résumé" (if context indicates the French word, not the English)

2. **Homophone disambiguation**
   Resolve homophones using context. In Spanish: "haya/halla/aya", "vaya/valla", "hay/ahí/ay". In French: "ou/où", "a/à", "son/sont". In German: "das/dass", "seit/seid". Flag each correction with [CORRECTED: original → correction].

3. **Proper noun correction**
   Fix names of people, companies, places, and products that the ASR engine phonetically approximated. Use context clues (speaker roles, topics discussed) to infer the correct name. Flag uncertain corrections with [INFERRED: best guess].

4. **Language-boundary artifacts**
   At points where speakers switch languages, ASR engines often garble the first word of the new language by applying the acoustic model of the previous language. Identify these boundary errors and correct them. Flag with [BOUNDARY FIX: original → correction].

5. **Technical term standardization**
   Restore correct capitalization and spelling of technical terms, product names, legal references, and standards that were transcribed phonetically (e.g., "gee dee pee are" → "GDPR", "pee ache dee" → "PhD").

6. **Do not change:**
   - Speaker labels
   - Timestamps
   - Intentional informal speech or dialect features
   - Content or meaning — only fix transcription errors, not speaking style

**Output format:**
Return the corrected transcript with the same structure as the input. Append a Corrections Log at the end listing every change made: [Timestamp] | [Original] | [Correction] | [Correction Type].

Language(s): [LANGUAGE(S)]
Domain: [e.g., legal, medical, academic, business]
Known speaker names or organizations: [list any you know, to help with proper noun correction]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Return the corrected transcript followed by the Corrections Log.
```

## Best Practices

**Provide known proper nouns:** If you know the names of speakers, companies, or key terms in advance, list them at the prompt start. This dramatically reduces inferred corrections and improves accuracy.

**Use the Corrections Log:** The log is not optional — it creates an audit trail that lets a human reviewer verify each change, which is essential for legal or compliance transcripts.

**Distinguish cleanup from translation:** This prompt corrects the source language in place. Do not use it as a substitute for the Translate Transcript to English prompt. Run cleanup first on the original language, then translate the cleaned transcript.

**Domain context matters for homophones:** Homophone disambiguation is more accurate when the domain is specified. "Derecho" in a Spanish legal transcript means something different than in a meteorology recording.

## Use Cases

- **Legal transcripts** - Correcting Spanish or French depositions where proper names and legal terms were phonetically mangled by the ASR engine
- **Medical recordings** - Restoring clinical terminology and patient names in non-English healthcare transcripts
- **Academic research** - Cleaning up interview transcripts in minority languages where ASR performance is lower
- **Multilingual customer support** - Fixing contact center transcripts where agents switched between English and Spanish mid-call
- **Media and journalism** - Cleaning foreign-language interview transcripts before they are sent to translators or published
- **Conference proceedings** - Correcting non-English presentations and Q&A sessions before archiving

## Example Output

**Corrected excerpt:**

```
[SPEAKER_02] [00:04:33] We need to review the cláusulas de rescisión [CORRECTED: "clausulas de rescision" → "cláusulas de rescisión"] before the meeting with señor [CORRECTED: "senor" → "señor"] Martínez [CORRECTED: "Martinez" → "Martínez"] on Thursday.

[SPEAKER_01] [00:04:41] Agreed. Also, the GDPR [CORRECTED: "gee dee pee are" → "GDPR"] requirements — we need to be sure the contrato [BOUNDARY FIX: "contra to" → "contrato"] covers data processing.
```

**Corrections Log:**

| Timestamp | Original | Correction | Type |
|-----------|----------|------------|------|
| 00:04:33 | clausulas de rescision | cláusulas de rescisión | Diacritic restoration |
| 00:04:33 | senor | señor | Diacritic restoration |
| 00:04:33 | Martinez | Martínez | Proper noun correction |
| 00:04:41 | gee dee pee are | GDPR | Technical term standardization |
| 00:04:41 | contra to | contrato | Boundary fix |

## Advanced Techniques

**Confidence threshold:** For uncertain corrections, add:
```text
For any correction where your confidence is below 80%, mark it [LOW CONFIDENCE] in both the transcript and the Corrections Log. Do not apply the correction — leave the original and flag it for human review.
```

**Glossary-driven correction:** Prepend a domain glossary to improve accuracy:
```text
Use this glossary to guide proper noun and technical term corrections:
- [Intended term] (may appear as [common ASR approximation])
```

**Two-pass approach:** Run cleanup once, then re-run with the corrected transcript and the Corrections Log as context to catch any errors missed in the first pass.

## Integration Tips

**Pre-translation step:** Always run Multilingual Transcript Cleanup before running Translate Transcript to English. Garbage in, garbage out — translation quality is directly tied to source quality.

**Version control:** Save both the original ASR output and the cleaned version. The Corrections Log bridges the two for audit purposes.

**Human-in-the-loop:** For high-stakes content (legal, medical, regulatory), treat LLM cleanup as a first pass and route [INFERRED] and [LOW CONFIDENCE] flags to a human reviewer.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
