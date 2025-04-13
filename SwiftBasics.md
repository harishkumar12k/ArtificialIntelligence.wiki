This is the beginning of exploring NLP in swift environment.

Following are the supporting of TokenUnit.

| NLTagScheme | Description | Supported Units |
|----|----|----|
| `.tokenType` | Basic token type (word, punctuation, etc.) | `.word`, `.sentence`, `.paragraph` |
| `.language` | Language detection | `.paragraph`, `.document` |
|`.script`|Script (e.g., Latin, Cyrillic)|`.word`, `.sentence`, `.paragraph`|
|`.lemma`|Lemmatized form (e.g., "running" → "run")|`.word`|
|`.lexicalClass`|Part of speech (noun, verb, etc.)|`.word`|
|`.nameType`|Named entity type (person, org, etc.)|`.word`, `.sentence`|
|`.nameTypeOrLexicalClass`|Combines nameType and lexicalClass|`.word`|
|`.gender`|Grammatical gender (not always available)|`.word` (limited languages)|
|`.aspect`|Verb aspect (perfective/imperfective)|`.word` (limited)|
|`.mood`|Verb mood (indicative, imperative)|`.word`|
|`.tense`|Verb tense (past, present, etc.)|`.word`|
|`.voice`|Verb voice (active/passive)|`.word`|
|`.sentimentScore`|Sentiment score (-1.0 to 1.0)|`.sentence`, `.paragraph`|

Project Path: [SwiftBasics](https://github.com/harishkumar12k/ArtificialIntelligence/tree/main/SwiftBasics)