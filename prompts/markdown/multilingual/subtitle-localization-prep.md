# Subtitle Localization Prep

**Category**: Multilingual
**Difficulty**: Advanced
**Estimated Tokens**: 800-1300
**Version**: 1.0.0

## Description

Prepare a multilingual transcript for subtitle and caption localization: segment content by speaker and timestamp, flag every language switch, normalize punctuation and line length for readability on screen, and output in SRT-compatible segments with language tags. Produces a localization-ready file that a translator or localization tool can act on immediately without manual reformatting.

## The Prompt

```text
I have a multilingual transcript that needs to be prepared for subtitle/caption localization. Please restructure it into localization-ready segments following these rules:

**Segmentation Rules:**
1. Maximum 42 characters per subtitle line (industry standard for readability)
2. Maximum 2 lines per subtitle segment
3. Minimum segment duration: 1 second
4. Maximum segment duration: 7 seconds
5. Split at natural speech boundaries (clause ends, sentence ends) — never split a proper noun or technical term across lines
6. Each speaker change must start a new segment

**Language Tagging:**
- Tag every segment with its primary language: [lang:en], [lang:es], [lang:fr], [lang:de], [lang:nl], etc.
- If a single segment contains two languages (code-switch within one utterance), tag both: [lang:en|es]
- Flag language switches at segment boundaries with: [SWITCH: en→es] on its own line between the two segments

**Punctuation Normalization:**
- Use standard English punctuation conventions for English segments; language-appropriate punctuation for non-English segments
- Replace ellipses with em dashes for mid-sentence breaks: "I think—" not "I think..."
- Remove filler words only if they do not affect meaning (remove "um", "uh", "er"; preserve "you know" if used for emphasis)
- Capitalize first word of each segment

**Output Format (SRT-compatible):**
```
[Segment number]
[Timecode: HH:MM:SS,mmm --> HH:MM:SS,mmm]
[lang:xx] [SPEAKER_LABEL]
[Line 1 of subtitle text]
[Line 2 of subtitle text if needed]

[SWITCH: xx→yy]  ← only when language changes between segments

[Next segment number]
...
```

**Localization Metadata Block (prepend to output):**
- Total segment count
- Language breakdown (number of segments per language)
- Switch points (timestamp list of every language change)
- Longest single-language run (number of consecutive segments in one language)
- Recommended localization workflow (single-translator or multi-translator based on language distribution)

Languages present: [LANGUAGES — specify all]
Primary intended audience language for final subtitles: [TARGET LANGUAGE]
Video format: [e.g., YouTube, broadcast TV, conference webcast, training video]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the localization metadata block followed by the complete SRT-compatible segmented output.
```

## Best Practices

**Use SRT or VTT output from TranscribeBee:** TranscribeBee' SRT format already provides segment numbers and timecodes that match the output format this prompt targets. This reduces the LLM's segmentation work and improves timecode accuracy.

**Specify video format:** Reading speed norms differ between YouTube (faster viewers, can rewind) and broadcast TV (no rewind, slower audiences). Video format affects how aggressively to split segments.

**Target language matters:** If you are preparing English source subtitles to be localized into Spanish, the LLM can flag segments that will expand significantly in Spanish (many English phrases are 20-30% shorter than their Spanish equivalents) and suggest pre-splitting those segments.

**Review language switch flags before sending to translators:** The [SWITCH] markers are decision points — your localization workflow needs to handle how to attribute translated segments to the correct translator if using multi-translator assignments.

## Use Cases

- **YouTube multilingual content** - Creators publishing interviews or panels where guests speak different languages, preparing for multi-language subtitle tracks
- **Corporate training videos** - International companies producing training content in multiple languages for a global workforce
- **Conference and event recordings** - Academic or industry conferences with multilingual presenters preparing archival subtitle files
- **Broadcast localization** - Documentary or news production preparing multilingual interviews for subtitle localization
- **E-learning platforms** - Course creators preparing lectures or interviews for caption compliance and translation
- **Legal video evidence** - Deposition or interview recordings requiring captioned and translated subtitle tracks for court submission

## Example Output

### Localization Metadata Block

```
LOCALIZATION METADATA
=====================
Total segments: 47
Language breakdown:
  - English [lang:en]: 29 segments (62%)
  - Spanish [lang:es]: 16 segments (34%)
  - Mixed [lang:en|es]: 2 segments (4%)

Language switch points:
  - 00:03:16 (en→es) — SPEAKER_02 first response
  - 00:11:41 (en→es) — Side conversation begins
  - 00:15:23 (es→en) — SPEAKER_01 closes meeting

Longest single-language run:
  - English: 14 consecutive segments (00:00:00–00:03:15)

Recommended workflow:
  Mixed content — use two translators: one EN→[TARGET] specialist,
  one ES→[TARGET] specialist. Assign by segment language tag.
  Hand mixed segments [lang:en|es] to the ES→[TARGET] translator.
```

### SRT-Compatible Output (excerpt)

```
1
00:00:08,000 --> 00:00:12,500
[lang:en] SPEAKER_01
Good morning, everyone.
Today we'll review the quarterly figures.

2
00:00:14,200 --> 00:00:18,800
[lang:en] SPEAKER_02
Thanks. Before we start—
did everyone see Friday's report?

[SWITCH: en→es]

3
00:00:22,400 --> 00:00:27,100
[lang:es] SPEAKER_02
Sí, lo revisé esta mañana.
Hay algunos puntos que me sorprendieron.

4
00:00:27,900 --> 00:00:32,600
[lang:en|es] SPEAKER_01
Agreed — especially the cifras
for the southern region.
```

## Advanced Techniques

**Reading speed validation:** Request a reading speed audit:
```text
After segmenting, calculate the characters-per-second (CPS) rate for each segment. Flag any segment exceeding 20 CPS as [FAST: X CPS] — these need to be split further or the video timing adjusted.
```

**Expansion buffer for target language:** If the final subtitles will be in a language that expands text (German, Finnish, Spanish expanding from English):
```text
For each English segment that exceeds 32 characters per line, add a note [EXPANSION RISK] — these are likely to overflow to a third line when translated into [TARGET LANGUAGE].
```

**WebVTT output:** For web video players that support cue styling, request WebVTT format instead:
```text
Output in WebVTT format instead of SRT. Include voice span tags: <v SPEAKER_01>text</v>
```

## Integration Tips

**Direct import to subtitle editors:** SRT-compatible output imports directly into Aegisub, Subtitle Edit, DaVinci Resolve, Adobe Premiere Pro, and Final Cut Pro subtitle tracks.

**Translation memory tools:** Import segments into SDL Trados, MemoQ, or Phrase TMS as a bilingual table — language tags drive segment-level translator assignment.

**Compliance workflows:** For broadcast and accessibility compliance (FCC, OFCOM, WCAG), pair this prompt with a reading speed audit to verify all segments meet the required CPS threshold before delivery.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
