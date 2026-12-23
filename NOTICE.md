# Parabible sample artifacts

A small sample of the artifacts the Parabible API server reads, compiled from the data as it stood on 2026-12-11: enough to run the server and try its API without the whole library. Point the server's `ARTIFACT_DIR` at this directory.

The server's code has its own licence. **The material here keeps the terms of the works it comes from, listed below. Some of it may not be used commercially, and some must be shared alike.** Whoever passes the sample on passes those terms on with it.

## Reuse

Parabible selected, normalized, indexed and reformatted these works. The licence of each source applies to its material. Adaptations of share-alike material are shared under the same licence. Keep these credits, indicate further changes and check separate permissions for third-party material.

- [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

## Texts

### Biblia Hebraica Stuttgartensia (Amstelodamensis) (`bible.bhsa`)

- Licence: Text: ETCBC BHSA, CC BY-NC 4.0. Apparatus notes: UBS HOTTP, CC BY-SA 4.0.
- Rights holders: ETCBC (Eep Talstra Centre for Bible and Computer) (linguistic annotations); United Bible Societies (HOTTP apparatus notes)
- BHSA: <https://dx.doi.org/10.17026/dans-z6y-skyh>
- Text-Fabric BHSA: <https://github.com/ETCBC/bhsa>
- HOTTP: <https://github.com/ubsicap/ubs-open-license/tree/main/HOTTP>

### Berean Standard Bible (`bible.bsb`)

- Licence: Public Domain (CC0)
- Berean Bible: <https://berean.bible/>
- Word alignment to `bible.bhsa` (ot): Clear-Bible/Alignments WLCM-BSB (Biblica); file WLCM-BSB-manual.json, Clear's own suffix and not a verified hand alignment. Licence: CC BY 4.0. <https://github.com/Clear-Bible/Alignments/tree/main/data/eng/alignments/BSB> Repaired and extended by Parabible.
- Word alignment to `bible.sblgnt` (nt): Clear-Bible/Alignments SBLGNT-BSB (Biblica); file SBLGNT-BSB-manual.json, Clear's own suffix and not a verified hand alignment. Licence: CC BY 4.0. <https://github.com/Clear-Bible/Alignments/tree/main/data/eng/alignments/BSB> Repaired and extended by Parabible.

### SBL Greek New Testament (`bible.sblgnt`)

- Licence: CC BY 4.0
- Rights holders: Logos Bible Software and the Society of Biblical Literature
- SBLGNT: <https://sblgnt.com/>
- Macula Greek: <https://github.com/Clear-Bible/macula-greek>

## Lexicons

### Brown-Driver-Briggs Hebrew and English Lexicon (`lexicon.bdb`)

- Licence: Public Domain (CC0)
- Rights holders: Clarendon Press, Oxford (1906); digital edition: Bible Aquifer
- Brown-Driver-Briggs Hebrew Lexicon: <https://github.com/BibleAquifer/BDBHebrewLexicon>
- Brown-Driver-Briggs Aramaic Lexicon: <https://github.com/BibleAquifer/BDBAramaicLexicon>

### UBS Greek New Testament Dictionary (`lexicon.sdbg`)

- Licence: CC BY SA 4.0
- Rights holders: UBS Dictionary of New Testament Greek, © United Bible Societies, 2023. Adapted from Semantic Dictionary of Biblical Greek: © United Bible Societies 2018-2023, which is adapted from Greek-English Lexicon of the New Testament: Based on Semantic Domains, Eds. J P Louw, Eugene Albert Nida © United Bible Societies 1988, 1989.
- UBS Greek New Testament Dictionary: <https://marble.bible/dictionary>
- Repository: <https://github.com/ubsicap/ubs-open-license>

### UBS Hebrew Old Testament Dictionary (`lexicon.sdbh`)

- Licence: CC BY SA 4.0
- Rights holders: UBS Dictionary of Biblical Hebrew © United Bible Societies, 2023. Adapted from Semantic Dictionary of Biblical Hebrew © 2000-2023 United Bible Societies.
- UBS Hebrew Old Testament Dictionary: <https://marble.bible/dictionary>
- Repository: <https://github.com/ubsicap/ubs-open-license>

## Also in the sample

- MACULA Greek Linguistic Datasets, available at <https://github.com/Clear-Bible/macula-greek/>. © 2022–2024 Biblica, Inc. (CC BY 4.0). Parabible converted the Greek morphology and syntax into token features and searchable structures. For the individual inputs, including glosses, see [MACULA’s source credits](https://github.com/Clear-Bible/macula-greek/blob/main/LICENSE.md).
- Greek lexical senses and Louw–Nida references in `lexicon.sdbg` come from the [UBS open dictionary](https://github.com/ubsicap/ubs-open-license#ubs-dictionary-of-the-greek-new-testament) (CC BY-SA 4.0). Parabible reformatted and linked the entries.
- The separate `louw_nida` feature on Greek tokens comes from `macula-greek-SBLGNT.tsv`. MACULA credits UBS MARBLE for those word-sense assignments and reports use by permission. The scope of onward permission for those assignments has not been confirmed.
- Bible Word Alignments © 2022 Clear Bible, Inc. (CC BY 4.0). See [alignment credits and terms](https://github.com/Clear-Bible/Alignments/blob/main/LICENSE.md) and the individual sources under the Berean Standard Bible above.
- The semantic domains on the Hebrew Bible's words, and `relations.tsv`, are from the UBS Dictionary of Biblical Hebrew (CC BY-SA 4.0), as the lexicon above.
- `families.tsv` is drawn from the derivation notes of Strong's dictionaries (public domain, as OpenScriptures publishes them) and from Parabible's own reading of Greek preverbs.
- `lemmas.tsv` is drawn from WordNet 3.0; Princeton's licence travels with it as `lemmas.LICENSE.txt`.
- The open and closed sections of the Hebrew Bible's page (petuhot and setumot) are the Leningrad Codex's. Most are as the BHSA carries them; those it leaves out are supplied from the Unicode/XML Leningrad Codex (<https://tanach.us/>), whose files are marked "Copyright C.V.Kimball 2013" and "Freely available"; no licence statement beyond that is recorded with it here.
- The names and kinds of the accents on the Hebrew Bible's words are read off the text by tables derived from the OpenScriptures AccentCatalog (`structure/OshbVerse/Script/AccentCatalog.js` in the Open Scriptures Hebrew Bible). Original work of the Open Scriptures Hebrew Bible available at <https://github.com/openscriptures/morphhb>. See the [project licence](https://github.com/openscriptures/morphhb/blob/master/LICENSE.md) (CC BY 4.0). Its coverage of these tables has not been independently confirmed.
- The Greek New Testament's paragraphs are the SBLGNT's own, from the XML published with the edition in 2010, as the LogosBible/SBLGNT repository holds it at commit `68d524d` (<https://github.com/LogosBible/SBLGNT>); John 7:53-8:11, which those files leave out, is paragraphed by Parabible. The 2010 files state no licence themselves. The repository's README now says "The SBLGNT is licensed under a Creative Commons Attribution 4.0 International License"; at that commit its licence file was the edition's earlier End User License Agreement.
