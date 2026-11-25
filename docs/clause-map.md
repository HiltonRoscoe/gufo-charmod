# Clause map

Character Model for the World Wide Web 1.0: Fundamentals, W3C Recommendation 15 February 2005. Pinned in `references/rec-charmod-20050215.html`.

Character Model for the World Wide Web: String Matching and Searching, W3C Working Draft 19 November 2015, is pinned in `references/wd-charmod-norm-20151119.html`. It is recorded. It is not axiomatized. Normalization forms are not classes. The drafts of 25 February 2004 and 27 October 2005 are the same unfinished document and are citations.

The queue edge is markup. The spine imports gUFO and markup only.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| Fundamentals Working Draft 22 August 2003 | Citation, different edition | `ontology/references.ttl` |
| Fundamentals Working Draft 29 November 1999 | Citation, different edition | `ontology/references.ttl` |
| Normalization Working Draft 19 November 2015 | Citation. Recorded. Not axiomatized | `ontology/references.ttl` and the norm leaves |
| Resource Identifiers Candidate Recommendation | Citation. Not axiomatized | `ontology/references.ttl` |
| Unicode, ISO/IEC 10646:2003, RFC 2119, RFC 2045, RFC 2046, IANA charset registry, RFC 3629 | Citation | `ontology/references.ttl`. ISO/IEC 10646 has no local text |

A class names the gUFO particular, then the stereotype. An identified encoding is a quality and uses `charmod:hasEncoding`, a subproperty of `gufo:hasReifiedQualityValue`. A character encoding is the quality value. Transcoding, reference processing, and string indexing are events. A character escape is the rule. The escape sequence is the string that spells it, and the two are disjoint. The rule is not a relator. No class is a direct `gufo:Kind` of `gufo:Object`. No class is named `charmod:Document`.

| Phase | Module | What it holds |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class |
| P2 | `ontology/fundamentals.ttl` | Recommendation classes and the seventy criteria |
| P3 | norm leaves in `ontology/clauses.ttl` | Recorded Working Draft sections |

Leaf ids are the extractor ids, including anchors the extractor took from the heading. A parent is a leaf when its opening has a provision row. Appendix D is recorded because it repeats the criteria.

| File | Clause id | Title | Phase | Status | Class |
|---|---|---|---|---|---|
| rec | `w3c-recommendation-15-february-2005` | W3C Recommendation 15 February 2005 | P2 | recorded |  |
| rec | `abstract` | Abstract | P2 | recorded |  |
| rec | `status-of-this-document` | Status of this Document | P2 | recorded |  |
| rec | `appendices` | Appendices | P2 | recorded |  |
| rec | `1-1-goals-and-scope` | 1.1 Goals and Scope | P2 | recorded |  |
| rec | `1-2-background` | 1.2 Background | P2 | recorded |  |
| rec | `def-legacyEnc` | 1.3 Terminology and Notation | P2 | recorded |  |
| rec | `2-conformance` | 2 Conformance | P2 | encoded | ConformanceCriterion, TextSpecification, Software, TextualContent |
| rec | `3-1-introduction` | 3.1 Introduction | P2 | recorded |  |
| rec | `3-2-units-of-aural-rendering` | 3.2 Units of aural rendering | P2 | encoded | Phoneme |
| rec | `C001` | 3.3 Units of visual rendering | P2 | encoded | Glyph |
| rec | `C002` | 3.3.1 Visual Rendering and Logical Order | P2 | encoded | LogicalOrder |
| rec | `C004` | 3.4 Units of input | P2 | encoded | Keystroke |
| rec | `C005` | 3.5 Units of collation | P2 | encoded | CollationUnit |
| rec | `C008` | 3.6 Units of storage | P2 | encoded | CodeUnit |
| rec | `C009` | 3.7 Summary | P2 | encoded | Character |
| rec | `4-1-character-encoding` | 4.1 Character Encoding | P2 | encoded | CharacterEncoding |
| rec | `Unicode_Encoding_Form` | 4.2 Transcoding | P2 | encoded | Transcoding |
| rec | `def-transcoding` | 4.3 Reference Processing Model | P2 | encoded | ReferenceProcessing |
| rec | `C078` | 4.4 Choice and Identification of Character Encodings | P2 | encoded | IdentifiedEncoding |
| rec | `C017` | 4.4.1 Mandating a unique character encoding | P2 | encoded | UnicodeEncodingForm |
| rec | `C018` | 4.4.2 Character encoding identification | P2 | encoded | IdentifiedEncoding |
| rec | `C033` | 4.5 Private use code points | P2 | encoded | PrivateUseCodePoint |
| rec | `C068` | 4.6 Character Escaping | P2 | encoded | CharacterEscape, EscapeSequence |
| rec | `C048` | 5 Compatibility and Formatting Characters | P2 | encoded | CompatibilityCharacter |
| rec | `6-1-string-concepts` | 6.1 String concepts | P2 | encoded | CharacterString, CodeUnitString, ByteString |
| rec | `def-grapheme-string` | 6.2 String indexing | P2 | encoded | StringIndexing, GraphemeCluster |
| rec | `C057` | 7 Referencing the Unicode Standard and ISO/IEC 10646 | P2 | encoded | RepertoireReference |
| rec | `a-1-normative-references` | A.1 Normative References | P2 | recorded |  |
| rec | `unicode40` | A.2 Other References | P2 | recorded |  |
| rec | `xpath` | B Examples of Characters, Keystrokes and Glyphs (Non-Normative) | P2 | recorded |  |
| rec | `sec-CharExamplesA5` | C Example text (Non-Normative) | P2 | recorded |  |
| rec | `tamil` | D List of conformance criteria (Non-Normative) | P2 | recorded |  |
| rec | `req-checklist` | E Changes since the Proposed Recommendation (Non-Normative) | P2 | recorded |  |
| rec | `f-acknowledgements-non-normative` | F Acknowledgements (Non-Normative) | P2 | recorded |  |
| norm | `w3c-working-draft-19-november-2015` | W3C Working Draft 19 November 2015 | P3 | recorded |  |
| norm | `h-abstract` | Abstract | P3 | recorded |  |
| norm | `h-sotd` | Status of This Document | P3 | recorded |  |
| norm | `h-toc` | Table of Contents | P3 | recorded |  |
| norm | `h-goals` | 1.1 Goals and Scope | P3 | recorded |  |
| norm | `h-structure` | 1.2 Structure of this Document | P3 | recorded |  |
| norm | `h-background` | 1.3 Background | P3 | recorded |  |
| norm | `h-terminology` | 1.4 Terminology and Notation | P3 | recorded |  |
| norm | `h-conformance` | 1.5 Conformance | P3 | recorded |  |
| norm | `conformance-1` | Conformance | P3 | recorded |  |
| norm | `h-definitioncasefolding` | 2.1 Case Folding | P3 | recorded |  |
| norm | `h-canonical_compatibility` | 2.2.1 Canonical vs. Compatibility Equivalence | P3 | recorded |  |
| norm | `h-composition_decomposition` | 2.2.2 Composition vs. Decomposition | P3 | recorded |  |
| norm | `h-normalization_forms` | 2.2.3 Unicode Normalization Forms | P3 | recorded |  |
| norm | `h-characterescapes` | 2.3 Character Escapes | P3 | recorded |  |
| norm | `h-unicodecontrols` | 2.4 Unicode Controls and Invisible Markers | P3 | recorded |  |
| norm | `h-legacycharacterencoding` | 2.5 Legacy Character Encodings | P3 | recorded |  |
| norm | `h-otherequivalences` | 2.6 Other Types of Equivalence | P3 | recorded |  |
| norm | `h-matchingalgorithm` | 3.1 The Matching Algorithm | P3 | recorded |  |
| norm | `h-convertingtocommonunicodeform` | 3.2 Converting to a Common Unicode Form | P3 | recorded |  |
| norm | `h-choice-of-normalization-form` | 3.2.1 Choice of Normalization Form | P3 | recorded |  |
| norm | `h-content-reqs` | 3.2.2 Requirements for Resources | P3 | recorded |  |
| norm | `h-non-normalizing` | 3.2.3 Non-Normalizing Specification Requirements | P3 | recorded |  |
| norm | `h-normalizing-spec` | 3.2.4 Unicode Normalizing Specification Requirements | P3 | recorded |  |
| norm | `h-expandingcharacterescapes` | 3.3 Expanding Character Escapes and Includes | P3 | recorded |  |
| norm | `h-handlingcasefolding` | 3.4 Handling Case Folding | P3 | recorded |  |
| norm | `h-formal-language` | 3.4.1 Requirements for Specifications | P3 | recorded |  |
| norm | `h-non-normalizing-requirements` | 3.4.2 Non-Normalizing Specification Requirements | P3 | recorded |  |
| norm | `h-handlingunicodecontrols` | 3.5 Handling Unicode Controls and Invisible Markers | P3 | recorded |  |
| norm | `h-searchingconsiderations` | 4.1 Considerations for Matching Natural Language Content | P3 | recorded |  |
| norm | `changeLog` | 5. Changes Since the Last Published Version | P3 | recorded |  |
| norm | `Acknowledgements` | 6. Acknowledgements | P3 | recorded |  |
| norm | `h-normative-references` | A.1 Normative references | P3 | recorded |  |
| norm | `h-informative-references` | A.2 Informative references | P3 | recorded |  |
