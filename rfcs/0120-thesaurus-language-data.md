# RFC-0120: Thesaurus data is Language data

Updates: [RFC-0011](0011-language-data-in-craft-i18n.md)

## 1. Summary

1. craft-i18n's Language data gains a third kind, the **thesaurus**, beside spelling dictionaries
   and hyphenation patterns. Upstream thesauri are MyThes `.dat` files, pinned and checked like the
   rest. English is committed, and a build embeds it only by opting in. Every other language is a
   download, separate from spelling. A locale with no usable upstream thesaurus can have one
   **written here**, in the same format, under the repository's own licence.
2. craft-proof in craft-libs reads it. Apps look synonyms up by the text's language, as they
   already check spelling, and stop carrying their own word lists.

## 2. Motivation

1. The thesauri in the suite are placeholders. WordCraft's `review.thesaurus` is a hardcoded list
   of 29 English words with exact matching only (wordcraft#5278). DeckCraft has its own built-in
   English list (deckcraft#549). Neither follows the language of the text, so every other
   language gets nothing.
2. RFC-0011 left the thesaurus out, and named it the likeliest item to bring back. It also listed
   what that takes: a format, its licences and a reader in craft-libs. This RFC answers those three.
3. The data exists for many languages. At the LibreOffice/dictionaries commit the manifest
   already pins (`4f1df64b`), there are 32 MyThes files. They cover among others ar, bg, ca,
   cs, da, de, en, es, fr, hu, id, it, mr, ne, nb, pl, pt-br, pt-pt, ro, ru, sk, sl, sv and uk.
   Most are 0.1–18.6 MB, and the largest (de) is 31.7 MB, within craft-proof's 64 MiB file
   limit. Two (lv, nn) are near-empty stubs of under 1.1 KB.
4. Some languages users ask for have no usable open thesaurus. For Hindi and Gujarati (§5)
   every source found is non-commercial, behind an agreement, or has no licence. Without the
   rule in §3.4, those languages would stay without a thesaurus for good.

## 3. Proposal

### 3.1 Scope

1. Language data is spelling dictionaries, hyphenation patterns, **thesauri** and the suite word
   list.
2. The craft-i18n PR that implements this updates its `GLOSSARY.md` (Language data; a new
   **Thesaurus** entry), `docs/language-data-format.md` and `language-data/README.md`, and amends
   ADR 0005 in two places:

   1. "English … is committed and embedded in every build that has `CRAFT_I18N_DIR`" gains an
      exception: the English thesaurus is committed, but only a build that opts in embeds it
      (§3.3.4).
   2. Thesauri for other languages are packs of their own, beside the Language pack (§3.2.4).

   The checker's rule that a manifest entry can't be English ("English is embedded, not a pack")
   stays as it is.
3. Grammar, autocorrect and the shared User word store stay outside, as in RFC-0011.
4. This RFC updates RFC-0011, so its PR adds `Updated by: RFC-0120` there and edits RFC-0011's
   Decision, "Not in this RFC" and "Open" in place to match.

### 3.2 Format

1. An upstream thesaurus is a MyThes `.dat` file, published unchanged under the fixed name
   `thesaurus.dat`. A thesaurus written in this repository (§3.4) is published beside it under
   the distinct name `thesaurus-local.dat`. The first line of either file names its encoding. Each
   entry is a `word|count` line followed by `count` meaning lines of the form
   `(part of speech)|synonym|synonym…`. Upstream files vary from that form, and §3.2.5 says how
   each variant is read.
2. The `.idx` index is not shipped. It is derived from the `.dat`, and the reader builds its own
   index when it loads the file, so only one file per source has to be pinned and checked.
3. `manifest.toml`'s `kind` gains `thesaurus` for pinned upstream files in every language except
   English, whose file is committed (§3.3.2) and has no manifest entry. A thesaurus written in
   this repository (§3.4) is committed under `language-data/<locale>/thesaurus-local.dat` and
   uses the distinct pack role `thesaurus-local`, so both inputs can coexist in the same pack
   without colliding on `(locale, kind)` and each retains its own licence and hash.
4. Publish a separate `thesauri.json` index using the format 1 pack fields. Each entry names
   a `<locale>-thesaurus.tar.zst` archive with its own URL, size and SHA-256, and sets
   `thesaurus` to true and `spelling` and `hyphenation` to false. English has no entry. A locale
   needs no entry in the spelling index to appear here. Existing `index.json` entries and archives
   stay unchanged.
   Each thesaurus archive contains one or both data files, their licences and a `pack.toml`.
   Each file has its own `[[source]]` entry:
   upstream files carry their pinned `url`, `commit`, `sha256`, `licence`, and `class`, while a
   committed `thesaurus-local.dat` records its repository path, `sha256`, `licence`, and
   `class` without an upstream `url` or `commit`. A locale that has only `thesaurus-local.dat`
   (and no upstream manifest entries) omits `thesauri.json`'s `source` and `pack.toml`'s `upstream`.
5. The reader accepts the forms the pinned files use, without changing the files:

   | Form | Example | Seen in | Read as |
   |---|---|---|---|
   | Bracketed label | `(noun)\|…`, `[n]\|…` | en, it, id | Part of speech, then synonyms |
   | `-` or empty first field | `-\|…`, `\|…` | de, es, pl, cs, da, sv | Synonyms with no part of speech |
   | Bare label | `น.\|…`, `prep\|…` | th, ro | Part of speech, then synonyms |
   | Label joined to a synonym | `(Sinônimo)anexar\|…` | pt-br, uk | The label, then the rest of that field as the first synonym |
   | No separator | `home` | mr | One synonym with no part of speech |

   1. A byte order mark before the encoding name is ignored (mr, ru), and so is space around a
      field. Empty fields are dropped, and a synonym repeated in one line is kept once.
   2. A headword that appears more than once (de has about 5,000) keeps the meanings of every
      entry, in file order. Exact duplicates are emitted once, as in §3.4.2.
   3. A `word|count` line starts a new entry even when the previous count promised more lines. A
      stray line between entries is skipped and counted. Neither fails the file.
   4. A meaning with no part of speech is a normal result, and apps show it without a label.
   5. Brackets in a synonym stay in its text unless they hold a known note. Position can't tell
      the two apart: `(nicht) wieder abgeben` needs its `(nicht)`, while the `(див.)` in
      `(див.) азбука` only means "see". craft-proof keeps a list of note labels for each locale,
      taken from its pinned file, such as `ugs.` and `salopp` (de), `див.` (uk) and
      `generic term` and `antonym` (en). A bracket at the start or end of a synonym is a note only
      when every comma-separated part of it is on that list. The locale's list applies to every
      source in §3.6.2, including files in the user's folder or on the system.
   6. A note is returned apart from the synonym's text. Apps may show it but insert only the text,
      so `latschen (ugs., salopp)` inserts `latschen`. A field that is only a note isn't a synonym.
      Any other bracket is shown and inserted as written, so a label missing from the list leaves
      extra text but never changes the meaning.
   7. An antonym is never returned as a synonym. Each locale's list also says which labels mean
      antonym. Such a label either follows one word, as in `table d'hote (antonym)` (en, ca, es, is,
      sk), or labels a whole line, as in `(антоним)|…` (ru) and `[ant]|…` (id). The reader returns
      those words as antonyms, apart from the synonyms. Only an exact label counts: `(ant Helvecia)`
      (gl) gives an older name, not an antonym.
   8. A file may give translations on purpose. The Marathi file does: `सैतान` lists `devil` and
      `demon` beside its Marathi synonyms, so that a writer also sees the English word. Each
      locale's list says whether its files do this and in which language. Only `mr` does, with
      English. For such a locale, a word written only in Latin script is English and any other word,
      including one that mixes scripts, is in the locale's language. Words in the headword's own
      language are its synonyms. The rest are returned as translations, apart from the synonyms and
      once per headword, and a line with nothing else isn't a meaning. So `सैतान` has `devil` as a
      translation, while the file's English headword `devil` has `demon` as a synonym and `सैतान`
      as a translation.

### 3.3 Licences

1. Apply craft-i18n ADR 0004 to each file. Quote the licence when evidence is weak.
   Many MyThes files are LGPL or GPL and therefore
   Download-only. Non-commercial, research-only and unlicensed data is Excluded.
2. At the LibreOffice revision in §8, [the English dictionary configuration][config] selects
   `en/th_en_US_v2.dat`. The [upstream README][source] identifies the US thesaurus as WordNet.
   Commit that file unchanged as `language-data/en-us/thesaurus.dat`, as SCOWL is, with the
   bundled licence beside it as `LICENCE-WordNet.txt`. Its `ATTRIBUTION.md` row records the pinned
   URL, SHA-256, licence and class. It is 18.6 MB, or about 4 MB compressed in a clone.
   The [bundled licence][notice] is WordNet 2.1 (Princeton University, 2005). It permits use,
   modification and redistribution for any purpose without royalties. Preserve the full notice,
   statements and disclaimer with every copy, including embedded copies. Record attribution in
   `ATTRIBUTION.md` and `NOTICE`. Do not use Princeton's name to advertise or publicise distribution.
3. Class this source as **Embeddable**. Before shipping it, add [`WordNet`][spdx] by amendment
   to [the suite allowlist](../standards/licences.md) and craft-i18n ADR 0004, and update
   craft-i18n's CI allowlist. Use the pinned 2.1 notice in packaging and licence checks.
   The SPDX example covers WordNet 3.0 (2006).
4. A build embeds no thesaurus by default, even with `CRAFT_I18N_DIR` set. `CRAFT_PROOF_EMBED`,
   including `all`, doesn't select one. A build opts in with a separate variable,
   `CRAFT_PROOF_EMBED_THESAURUS`, a comma-separated list: `en` takes the committed English file,
   and any other locale must name an Embeddable thesaurus pack that is already downloaded.
   With `CRAFT_I18N_REQUIRED=1`, a named thesaurus that is missing is an error. WordCraft and
   DeckCraft set `en` for offline lookup (wordcraft#5278).
5. English is never downloaded. A build that doesn't opt in has an English thesaurus only from
   the user's chosen folder or the system (§3.6.2).

### 3.4 Thesauri written here

1. When a locale has no usable upstream thesaurus, or one that lacks common words, a thesaurus
   may be written in this repository, at `language-data/<locale>/thesaurus-local.dat`, in the
   §3.2 format. It is committed under the repository's licence (`Embeddable`), carries the
   `thesaurus-local` pack role and its own hash, and goes in that locale's thesaurus pack, not in
   the default embedded set. An English one has no pack and is embedded with the English
   thesaurus (§3.3.4). This follows ADR 0005's rule for `<locale>/words.txt`: written here,
   committed, and shipped in the pack. If a locale has only `thesaurus-local.dat` and no
   upstream manifest entries, `language-packs` still packages it as a pack (with its locale
   endonym).
2. When a locale has both an upstream `thesaurus.dat` and a local `thesaurus-local.dat`, the
   reader loads both, decodes each to UTF-8 NFC, and merges them. When both files have the same
   headword, upstream meanings come first and local meanings are appended; `thesaurus-local.dat`
   never removes or replaces upstream meanings. An exact duplicate meaning line (same part of
   speech, normalized synonym list and normalized antonym list) is emitted once. Additions go into `thesaurus-local.dat`;
   removing or replacing an incorrect upstream meaning must go upstream, never into the upstream
   file in this repository (ADR 0004).
3. Lists are written from the writer's own knowledge of the language. They are never copied or
   converted from another thesaurus, dictionary or wordnet. This is the clean-room rule
   translations already follow.
4. `ATTRIBUTION.md` records each list as it records translations: who wrote it, any AI
   assistance, and whether a native speaker reviewed it. A list starts small and grows through
   ordinary PRs.

### 3.5 Checks

1. CI checks an upstream `thesaurus` entry in `manifest.toml` like any other manifest entry (pin,
   size, licence, class). The committed English file is checked offline on every run: its bytes
   match the size and SHA-256 recorded in `ATTRIBUTION.md`, it parses, and at least three common
   words, including a British spelling such as `colour`, have a meaning. Those words live in
   the test, since `checks/` holds only manifest locales. For a committed `thesaurus-local.dat`,
   offline CI checks its size (1 byte to 64 MiB), `Embeddable` / repository licence,
   `ATTRIBUTION.md` record, and §3.5.3.
2. `checks/<locale>.toml` gains a `thesaurus` array of at least three common words for every
   locale with a published thesaurus pack, unless its thesaurus is excluded with
   `thesaurus_hidden = true` and `thesaurus_reason = "..."`. Each word must have at least one
   meaning in `thesaurus.dat`, in `thesaurus-local.dat`, or in their merged result.
   With `CRAFT_I18N_FETCH=1`, the load-and-check test loads each published thesaurus through
   craft-proof's reader and checks those words. If the thesaurus fails or is hidden, record
   `thesaurus_reason` and omit the upstream file. If the locale has a `thesaurus-local.dat` that
   passes on its own, the pack ships with that file alone; otherwise omit its archive and index
   entry. Spelling still ships.
3. A file written here is checked offline on every CI run: it parses, its first line is `UTF-8`,
   its text is NFC, and every headword has at least one meaning. Each of its meaning lines starts
   with `(part of speech)|` or `-|`; it uses no other §3.2.5 form.
4. craft-proof has an offline test for each §3.2.5 form and rule, including that
   `(nicht) wieder abgeben` keeps its `(nicht)` and that neither antonym form reaches the
   synonyms, nor does a translation in the Marathi file, for a Marathi or an English headword.
   The §3.5.2 load-and-check test loads every published upstream file unchanged, reports the lines
   it skipped, and fails if they are more than 1 in 1,000.
5. The load-and-check test also checks the language of a thesaurus whose locale isn't written in
   Latin script. It fails if more than 1% of headwords are in another script or have a synonym
   that is. Such an upstream file is hidden with `thesaurus_hidden` and a `thesaurus_reason` until
   upstream fixes it, and a local file can still ship (§3.5.2). The reader
   doesn't filter it, and the pinned file isn't edited. This check can't see foreign words in the
   locale's own script.
   For a locale whose file gives translations on purpose (§3.2.5.8), Latin-script headwords and the
   translations don't count towards that 1%, but the check also fails if any headword has no word in
   the locale's own script. A locale joins that list only when the file's author or its
   documentation says the words are intended, never just to pass this check.

### 3.6 Reader

1. craft-proof gains a thesaurus reader. It reads both UTF-8 and the legacy 8-bit encodings
   MyThes files declare, and builds its index when it loads a file.
2. Lookup follows the text's language (never script alone). It looks in the user's chosen
   folder, then an installed thesaurus pack, then the thesaurus embedded in the build, then a
   system MyThes file where one exists. Regional locales fall back as §3.6.6 says.
   When a pack or the build contains both `thesaurus.dat` and `thesaurus-local.dat`, the reader
   merges them as specified in §3.4.
3. Lookup works on NFC text and folds case only in scripts that have case. When a word is not a
   headword, the reader tries its base forms from that locale's spelling dictionary (affix
   stripping), so inflected forms find their entry.
4. A result groups synonyms by meaning and part of speech, keeps antonyms (§3.2.5.7) and
   translations (§3.2.5.8) apart, and says which of three states applies: no thesaurus for this
   language, no synonyms for this word, or synonyms found. A word with only antonyms or
   translations is in the second state. Apps show the first two differently
   ([app-agents.md](../standards/app-agents.md) rule 15).
5. Apps reach the thesaurus only through craft-proof and add no thesaurus data of their own.
   Roll out support in this order. The current font-store unpacker rejects unknown root files,
   so adding a thesaurus to an existing archive would break installation of spelling too.

   1. Land both changes in craft-libs first. Teach font-store to read the new index, accept both
      §3.2 filenames in thesaurus packs and install them as §3.7.2 says. Teach craft-proof to read
      them and to embed English on opt-in. Test both files together, existing spelling packs and
      rejection of unknown files.
   2. Then publish the checked data and index in craft-i18n after the §3.3 licence updates.
   3. Finally, apps update their pins together, or pin compatible craft-libs before craft-i18n.
      WordCraft and DeckCraft remove their built-in lists only once offline English lookup works.
6. In each place §3.6.2 names, the reader tries the text's own locale, then its regional fallback:

   1. Every English (en-GB, en-CA, en-AU, en-NZ and the rest) falls back to the en-US
      thesaurus. Upstream does the same: its configuration lists those locales for
      `th_en_US_v2.dat`, and its README says en_GB uses it. The file has British headwords of its
      own (`colour`, `organise`, `centre`), so a British word is looked up as written.
      Base forms (§3.6.3) still come from the text's own English dictionary.
   2. Any other regional locale falls back to its language, as ADR 0005 says: `de-at` uses `de`.
      It never falls back to another region: `pt-br` doesn't use `pt-pt`.

### 3.7 Downloads and consent

1. The largest thesaurus, German, is 31.7 MB before compression.
   Download each locale's thesaurus, other than English (§3.3.5), separately through font-store
   under the existing Language data consent (craft-libs#223). Show the archive size
   from §3.2 before download. Installing spelling never fetches a thesaurus. No additional
   consent prompt or setting is needed.
2. Store the two packs apart, so that installing, removing or failing to update either leaves the
   other usable. font-store replaces `language-packs/<locale>/` whole and keys its record by
   locale, so a thesaurus pack never goes there:

   | | Language pack (unchanged) | Thesaurus pack |
   |---|---|---|
   | Folder | `<store>/language-packs/<locale>/` | `<store>/thesaurus-packs/<locale>/` |
   | Installed record, keyed by locale | `language-packs.json` | `thesaurus-packs.json` |
   | Cached index | `language-packs.json` | `thesauri.json` |

   A separate root, rather than `language-packs/<locale>-thesaurus/`, keeps the folder name equal
   to `pack.toml`'s `locale`, which craft-proof requires. It also keeps apps on an older
   craft-libs that share the store from reporting the folder as a broken pack.
3. font-store gives the folder as `thesaurus_packs_dir()`, and apps pass it to craft-proof's new
   `set_thesaurus_packs_dir`, beside `set_packs_dir`. `set_packs_dir` keeps its meaning and never
   looks for thesauri. Without a spelling dictionary, skip §3.6.3's base-form step.

## 4. What this asks of each app

1. Look synonyms up through craft-proof, by the text's language.
2. Follow §3.6.5 when updating pins and retiring built-in lists.
3. Show "no thesaurus for this language" and "no synonyms for this word" as different states,
   in the GUI and in automation results.
4. If you show translations (§3.2.5.8), put them after the synonyms under their language's name, such
   as "English" or "Marathi", and never among the synonyms.

## 5. Hindi and Gujarati: why §3.4 is needed

Sources checked on 2026-12-09. None can be published under ADR 0004:

| Source | Terms found | Class |
|---|---|---|
| Hindi WordNet (CFILT, IIT Bombay) | GPL-3.0 for the code and GNU FDL for the lexicon on the project page, but commercial use needs a countersigned agreement and the download is behind a registration form; LDC distributes it under its own agreement (LDC2008L02) | Excluded (commercial-use condition; no pinnable file) |
| IWN-En (cfiltnlp/IWN-En) | CC BY-NC-SA 4.0 | Excluded (non-commercial) |
| IndoWordNet, the only Gujarati wordnet | No licence stated; browse online only | Excluded |
| pyiwn | CC BY-SA 4.0 on the package, but it bundles IndoWordNet data whose upstream terms are non-commercial | Excluded (contradictory) |
| LibreOffice/dictionaries `hi_IN`, `gu_IN` | Spelling only, no thesaurus | — |

Marathi (`mr_IN/th_mr_IN_v2.dat`) and Nepali (`ne_NP/th_ne_NP_v2.dat`) do have upstream
thesauri, but those cover only Marathi and Nepali; script alone never chooses a thesaurus. The
Marathi file also gives English words: 4,387 of its 34,294 headwords are English, and 23,700 of the
others list at least one English word (`घर` lists `home` and `universe`). Its author
[added them on purpose][marathi], as translations. Every Marathi headword has Marathi synonyms
too, so the file ships unchanged and the reader keeps translations apart (§3.2.5.8). The Nepali file
has no such words, and neither do the Arabic, Bulgarian, Russian, Thai and Ukrainian files.

Hindi returns "no thesaurus for this language" until a Hindi source is installed; it does not
return Marathi or Nepali synonyms. Hindi and Gujarati would be the first locales with thesauri
written here, by native speakers, following §3.4.

## 6. Alternatives

1. **Keep thesauri in each app** (status quo). This is the drift RFC-0011 ended for spelling.
   Two apps already have two different English lists.
2. **A separate thesaurus repository.** This means a second data repository with its own pins,
   checks and release. Packs, licences and checks already exist in craft-i18n.
3. **Convert wordnets (Open English WordNet, Open Multilingual Wordnet) into MyThes here.** This
   publishes derived files, which ADR 0004 doesn't allow, and adds a build step to the data
   repository. LibreOffice already publishes English in MyThes format (§3.3).
4. **Upstream files only, without §3.4.** Simpler, but Hindi, Gujarati and every other language
   with no open thesaurus would get none.

## 7. Open

1. **Antonyms and related words.** The reader keeps the antonyms upstream marks out of the synonyms
   (§3.2.5.7). Whether apps show them, and whether files written here can mark antonyms and related
   words, is left open.
2. **Web build.** As with spelling, the web build is English-only until the font store works
   there.

## 8. References

- RFC-0011, RFC-0093; craft-i18n ADR 0002, 0004, 0005, `docs/language-data-format.md`,
  `GLOSSARY.md`; craft-i18n#513
- wordcraft#5278, #3583, #993; deckcraft#549
- LibreOffice/dictionaries at `4f1df64b2e8e14751aa7c2205d170ca016071315`
  (English SHA-256 `8a3e4637450b7277428da248f0a604b5c92942bc30507220c051181462340f39`).

[config]: https://github.com/LibreOffice/dictionaries/blob/4f1df64b2e8e14751aa7c2205d170ca016071315/en/dictionaries.xcu
[source]: https://github.com/LibreOffice/dictionaries/blob/4f1df64b2e8e14751aa7c2205d170ca016071315/en/README_en_GB_thes.txt
[notice]: https://github.com/LibreOffice/dictionaries/blob/4f1df64b2e8e14751aa7c2205d170ca016071315/en/WordNet_license.txt
[spdx]: https://spdx.org/licenses/WordNet.html
[marathi]: https://github.com/storytold/craft-contrib/pull/120#issuecomment-8084182919
