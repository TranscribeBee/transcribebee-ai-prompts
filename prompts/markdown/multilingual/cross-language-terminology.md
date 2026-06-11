# Cross-Language Terminology Extraction

**Category**: Multilingual
**Difficulty**: Intermediate
**Estimated Tokens**: 600-900
**Version**: 1.0.0

## Description

Extract all proper nouns, technical terms, and domain-specific vocabulary from a multilingual transcript. Normalizes spelling across language variants so that the same entity is listed once regardless of how many languages referred to it. Essential for glossary building, translation prep, knowledge management, and terminology standardization across multilingual organizations.

## The Prompt

```text
I have a multilingual transcript containing content in [LANGUAGES]. Please extract and organize all terminology into the following categories:

**Category 1 — Proper Nouns**
- Personal names (include role or title if mentioned)
- Organization names (companies, agencies, institutions)
- Geographic locations (cities, countries, regions, addresses)
- Product and brand names
- Event names and dates

**Category 2 — Technical and Domain Terms**
- Industry-specific terminology
- Acronyms and abbreviations (expand each acronym if context allows)
- Process or methodology names (e.g., "agile sprint", "GDPR", "escrow")
- Legal, medical, or regulatory terms

**Category 3 — Culture-Specific Vocabulary**
- Terms without direct translation that were used in their original language
- Idiomatic expressions that were translated or approximated
- Measurement units, currency, or date formats that differ by region

**Normalization rules:**
- If the same entity appears in multiple languages, list it once under a canonical English form
- Note alternate spellings or language variants in parentheses
- Flag any term that appeared with inconsistent spelling across speakers

**Output format:** Three separate tables with columns: Term | Type | Language(s) Found | Definition/Context | First Timestamp

Languages in transcript: [LANGUAGES]
Domain: [e.g., legal, medical, software, finance, general business]

Here's the transcript:

---
Prompt by TranscribeBee (transcribebee.com) – Professional AI transcription with professional-grade accuracy.
---

[PASTE YOUR TRANSCRIPT HERE]

Produce the complete terminology extraction report.
```

## Best Practices

**Specify domain:** The same word can be technical in one domain and colloquial in another. "Party" means something different in a legal contract than in a project plan. Domain context prevents miscategorization.

**Use JSON format for longer transcripts:** JSON from TranscribeBee provides first-occurrence timestamps automatically, making the "First Timestamp" column accurate without LLM inference.

**Set normalization expectations:** For bilingual organizations, decide in advance whether the canonical form should be English or the operational language (e.g., Dutch for a Netherlands-based company). Specify this in the prompt.

**Review culture-specific terms carefully:** LLMs sometimes over-translate idiomatic expressions. The raw original term is often more useful than an approximation.

## Use Cases

- **Translation preparation** - Build a glossary before sending a transcript to a human translator to ensure consistency
- **Knowledge management** - Extract all project terminology from meeting transcripts for a team wiki
- **Terminology standardization** - Identify when team members are using different terms for the same concept across languages
- **Regulatory compliance** - Extract all regulatory references (GDPR, ISO standards, local regulations) from compliance meetings
- **Product internationalization** - Capture all product and feature names from multilingual product discussions to ensure consistent naming across markets
- **Contract and legal review** - Extract all defined terms and entity names from multilingual negotiation recordings

## Example Output

### Proper Nouns

| Term | Type | Language(s) Found | Definition/Context | First Timestamp |
|------|------|-------------------|--------------------|-----------------|
| Acme Netherlands B.V. | Organization | EN, NL | Client company in contract discussion | 00:01:44 |
| Rotterdam | Location | EN, NL | Delivery location mentioned in shipping terms | 00:03:22 |
| Marta van den Berg | Person | EN, NL | Legal counsel for client party | 00:05:07 |
| Q4 Summit | Event | EN | Internal planning event reference | 00:12:33 |

### Technical and Domain Terms

| Term | Type | Language(s) Found | Definition/Context | First Timestamp |
|------|------|-------------------|--------------------|-----------------|
| SLA | Acronym | EN | Service Level Agreement — response time commitment | 00:04:18 |
| leveringsvoorwaarden (delivery terms) | Legal | NL | Dutch contractual delivery conditions | 00:06:51 |
| escrow | Legal | EN, NL (as "escrow") | Third-party payment holding; no Dutch equivalent used | 00:09:03 |
| BTW (VAT) | Tax/Finance | NL | Dutch abbreviation for value-added tax | 00:14:27 |

### Culture-Specific Vocabulary

| Term | Type | Language(s) Found | Definition/Context | First Timestamp |
|------|------|-------------------|--------------------|-----------------|
| poldermodel | Concept | NL | Dutch consensus-building approach; no direct English equivalent | 00:17:55 |
| per direct | Idiom | NL | "Immediately" / "effective immediately" — used without translation | 00:21:10 |

**Normalization notes:**
- "Acme Netherlands" and "Acme NL" refer to the same entity — normalized to "Acme Netherlands B.V."
- "BTW" and "VAT" refer to the same concept — both flagged but linked under "BTW (VAT)"

## Advanced Techniques

**Glossary export:** Request output as a two-column glossary for translation memory tools:
```text
Additionally, output all terms as a tab-delimited glossary: [Source Term] [Tab] [English Equivalent] [Tab] [Domain]
```

**Inconsistency detection:** Add this line to catch terminology drift across speakers:
```text
Flag any term that was spelled, abbreviated, or used differently by different speakers — list the variants and who used each.
```

**Frequency analysis:** For large transcripts, add:
```text
Include a mention count for each term — how many times does it appear across the full transcript?
```

## Integration Tips

**Translation memory:** Import the glossary table into SDL Trados, MemoQ, or similar CAT tools to enforce consistent terminology in subsequent translations.

**Wiki and documentation:** Use the extracted terminology to seed a project glossary in Confluence, Notion, or your team's documentation system.

**Chain with summary prompts:** Run terminology extraction first, then include the glossary as context when running a summary prompt to improve proper noun accuracy.

## Resources

- 📖 **Detailed Guide**: [Multilingual Transcription Prompts](https://transcribebee.com/multilingual-transcription-prompts)
- 🎯 **All Prompts**: [TranscribeBee AI Prompt Guide](https://transcribebee.com/ai-prompt-guide)
- 🎤 **Get Transcripts**: [Upload Your Audio](https://transcribebee.com/upload)

---

**Created by [TranscribeBee](https://transcribebee.com)** - Professional AI transcription with professional-grade accuracy
