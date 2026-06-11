# Code-Switching Analysis

**Category**: Multilingual
**Difficulty**: Advanced
**Estimated Tokens**: 900-1400
**Version**: 1.0.0

## Description

Find every point where speakers switched languages in a transcript, extract the surrounding context, classify the type of switch, and output a structured code-switching timeline. Designed for linguists, researchers, and anyone who needs to understand language dynamics, power relationships, or communication patterns in multilingual recordings.

## The Prompt

```text
I have a multilingual transcript where speakers switch between [LANGUAGE_1] and [LANGUAGE_2]. Please perform a detailed code-switching analysis with the following outputs:

**Part 1 — Code-Switching Timeline**
For each language switch, document:
- Timestamp of the switch
- Speaker who initiated it
- Direction of switch (e.g., English → Spanish, or Spanish → English)
- The exact utterance (or first 20 words) where the switch occurs
- Switch type (see classification below)
- Trigger context (what immediately preceded the switch)

**Switch Type Classification:**
- INTER-SENTENTIAL: Switch at a sentence or clause boundary
- INTRA-SENTENTIAL: Switch within a single sentence
- TAG: A word or short phrase in a second language inserted into an otherwise monolingual utterance (e.g., "you know", "¿verdad?", "oder?")
- BORROWING: A single word from a second language used because there is no natural equivalent in the first (technical terms, proper nouns, culture-specific words)
- EMBLEMATIC: A conventionalized phrase in a second language (greetings, affirmations, oaths)

**Part 2 — Pattern Summary**
After the timeline, provide:
1. Total number of switches detected
2. Breakdown by switch type (count and percentage)
3. Breakdown by speaker (who switches most, and in which direction)
4. Apparent triggers (e.g., topic change, new participant, emotional intensity, technical vocabulary)
5. Observed asymmetries (e.g., does one speaker consistently accommodate the other's language preference?)
6. Any notable patterns — e.g., a speaker always switches to [LANGUAGE_2] when expressing disagreement

**Part 3 — Annotated Excerpts**
Select the 3 most linguistically interesting code-switching moments from the transcript and provide:
- Full context (5 turns before and after)
- Analysis of why the switch likely occurred
- Functional role of the switch in the interaction

Languages: [LANGUAGE_1] and [LANGUAGE_2]
Recording context: [e.g., academic interview, business negotiation, family conversation, bilingual classroom]
Purpose of analysis: [e.g., linguistic research, communication training, organizational culture review]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the complete three-part code-switching analysis.
```

## Best Practices

**Use JSON or SRT format:** Precise timestamps are essential for this analysis. TranscribeBee' JSON format with `start` and `end` fields per utterance gives the cleanest results.

**Specify recording context:** The functional interpretation of a code-switch differs substantially between a family dinner and a corporate boardroom. Context shapes the analysis.

**Define your purpose:** Researchers studying accommodation theory need different outputs than a communication coach reviewing team meetings. Specifying purpose calibrates the LLM's analytical lens.

**Validate switch types:** For academic use, verify the LLM's switch type classifications against the transcript. LLMs occasionally conflate INTRA-SENTENTIAL and BORROWING switches.

## Use Cases

- **Linguistic research** - Studies of bilingual communities, language contact phenomena, and accommodation theory
- **Organizational communication** - Analyzing how language dynamics in multilingual teams affect inclusion and decision-making
- **Language teaching** - Identifying patterns in learner language for targeted instruction
- **Bilingual program evaluation** - Assessing how effectively teachers maintain target language use in immersion classrooms
- **Sociolinguistic fieldwork** - Documenting code-switching patterns in community recordings
- **Media analysis** - Analyzing code-switching in bilingual broadcast media or podcasts

## Example Output

### Code-Switching Timeline (excerpt)

| # | Timestamp | Speaker | Direction | Switch Type | Trigger Context |
|---|-----------|---------|-----------|-------------|----------------|
| 1 | 02:14 | SPEAKER_02 | EN → ES | INTER-SENTENTIAL | Addressing SPEAKER_03 directly for first time |
| 2 | 04:38 | SPEAKER_02 | ES → EN | BORROWING | Inserting "KPI" into otherwise Spanish utterance |
| 3 | 07:55 | SPEAKER_01 | EN → ES | TAG | Appending "¿verdad?" as a solidarity marker |
| 4 | 11:20 | SPEAKER_03 | ES → EN | EMBLEMATIC | Opening with "Okay, so—" before reverting to Spanish |
| 5 | 14:02 | SPEAKER_02 | EN → ES | INTRA-SENTENTIAL | Mid-clause switch during expression of disagreement |

### Pattern Summary (excerpt)

**Total switches detected:** 23 across a 22-minute transcript (~1.05 switches/minute)

**By type:**
- BORROWING: 9 (39%) — predominantly technical and business vocabulary
- INTER-SENTENTIAL: 7 (30%)
- TAG: 4 (17%)
- INTRA-SENTENTIAL: 2 (9%)
- EMBLEMATIC: 1 (4%)

**Notable asymmetry:** SPEAKER_01 (English dominant) switches to Spanish 8 times; SPEAKER_03 (Spanish dominant) switches to English only twice. SPEAKER_02 (balanced bilingual) initiates the most switches (13/23) and functions as a linguistic bridge.

## Advanced Techniques

**Quantitative export:** Request switch frequency per 5-minute interval for visualization:
```text
Also output a table: [Time Segment | Switch Count | Dominant Direction] for each 5-minute block.
```

**Motivation tagging:** Add a fourth annotation to each switch:
```text
For each switch, also classify the apparent social function: SOLIDARITY (building rapport), TOPIC SHIFT (marking a new subject), EXCLUSION (directing speech to a subset of participants), PRECISION (using technical term in stronger language), or EMOTIONAL (expressing affect).
```

**Disfluency tracking:** For learner language research:
```text
Note any disfluencies (false starts, repetitions, extended pauses) that immediately precede a switch — these may indicate processing effort at language boundaries.
```

## Integration Tips

**Research workflows:** Export the timeline table to CSV for statistical analysis in R or Python.

**Communication training:** Use the annotated excerpts in Part 3 as case studies for training multilingual teams on language accommodation strategies.

**Chain with Language Identification:** Run Language Identification first to confirm which languages are present, then feed those language names into this prompt.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
