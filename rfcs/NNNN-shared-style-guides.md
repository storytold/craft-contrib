# RFC-NNNN — Shared style guides, version 2

## 1. The problem

1. A designer wants to give a writer and a presenter the same house style. The writer needs 12 pt body text and a particular paragraph rhythm. The presenter needs 20 pt body text. Both want the same brand colors and fonts. A writer with an existing document may want just the paragraph settings, keeping the document’s theme, default style and section breaks.
2. [ArtCraft #2182](https://github.com/storytold/artcraft/issues/2182#issuecomment-7546870613) describes that use case. [craft-libs #8211](https://github.com/storytold/craft-libs/issues/8211) and [PR #8291](https://github.com/storytold/craft-libs/pull/8291) propose an offline v1 reader for a JSON manifest and a companion `.thmx`. That work can be reviewed independently. This RFC asks what the next shared format should promise.
3. A more ambitious request is to describe how a report is assembled. A cover, a chapter opening and a wide table can require different page layouts. A rule tied to a printed page number breaks as soon as the text moves. A rule tied to a heading can require a new section and change inherited headers. We need agreement about which decisions belong in the shared file.

## 2. Proposed decision

1. Adopt a versioned JSON format for shared style guides. Use `.wss` as the suggested filename extension and also accept `.json`. Use `schemaVersion` to identify the format. WordCraft and DeckCraft are the first consumers. A guide uses medium names such as `page` and `slide`, so other editors can participate without app-specific keys.
2. Define the text and theme contract in §3 and optional named page layouts in §4. Both can be implemented independently. Seek feedback on §5 now and defer standardizing automatic page systems to a follow-up decision. This gives an author a useful layout feature without committing every reader to a rule engine.
3. Put parsing, validation, the shared model and conformance examples in `craft-libs`. Each editor owns mapping to its document model, previews, editing, undo and file export. This RFC sets no UI design and does not require every editor to implement every medium.

## 3. Themes and named styles

1. A v2 guide contains `schemaVersion: 2`, a display `name` and at least one nonempty `styles` or `pageStyles` map. A text guide includes a `theme`. A layout-only guide may omit both `theme` and `styles`. A section layout never changes the font size represented by `styles.<role>.page.sizePt`.
2. A theme is either the name of a sibling `.thmx` package or inline `fonts` and `colors` maps. Both resolve to the same two Latin font roles, `major` and `minor`, and twelve theme color slots. The inline form carries only that subset. It cannot reproduce every part of a theme package. Retain the package reference when those other parts matter.
3. Preserve linked colors, including `lumMod` and `lumOff` in that order. Keep fixed RGB, automatic color and an omitted color distinct. Keep explicit typeface names distinct from theme font references. Retain the v1 weight rules and informational `fontSources`. Opening a guide never downloads a font or follows a publisher URL.
4. Give `normal` and `bodyText` independent meanings on pages. A reader for the earlier WordCraft prototype maps its legacy page role `body` to Normal. That mapping does not redefine a slide’s body placeholder. Reject ambiguous mappings before applying a guide. A style that supplies only `bold` preserves the surrounding font and size.
5. Allow an optional `paragraph` object on paragraph roles. It can specify alignment, line spacing, space before and after, and indents. Use points for distances and a ratio for multiple line spacing. Omitted properties preserve the destination. A character style cannot specify paragraph settings.
6. This example reuses an existing theme. The named companion must be supplied alongside the JSON.

   ```json
   {
     "schemaVersion": 2,
     "name": "Field notes",
     "theme": "FieldNotes.thmx",
     "styles": {
       "normal": { "page": { "sizePt": 10 } },
       "bodyText": {
         "font": { "themeRole": "minor", "weight": 400 },
         "color": { "slot": "dk1" },
         "page": { "sizePt": 12 },
         "slide": { "sizePt": 20 },
         "paragraph": {
           "lineSpacing": { "rule": "multiple", "value": 1.15 },
           "spaceAfterPt": 6
         }
       }
     }
   }
   ```

## 4. Reusable page layouts

1. A page style is a named set of geometry properties that an author can apply to an existing section. Distances on paper use millimetres. A margin set specifies top and bottom plus either left/right or inside/outside. The gutter adds binding space. Reject impossible geometry. Report changes that would affect the whole document, such as enabling mirrored margins, before applying them.
2. A guide can carry only a page layout. The following complete example leaves text, theme, numbering, header and footer content, links and section boundaries alone.

   ```json
   {
     "schemaVersion": 2,
     "name": "One-column brief",
     "pageStyles": {
       "brief": {
         "name": "A4 brief",
         "paper": "A4",
         "orientation": "portrait",
         "marginsMm": { "top": 24, "right": 20, "bottom": 17, "left": 20 },
         "gutterMm": 0,
         "columns": { "count": 1 },
         "headerDistanceMm": 12.7,
         "footerDistanceMm": 12.7
       }
     }
   }
   ```

## 5. Page systems for discussion

1. Should a later `pageSystems` map describe the sequence of layouts? Consider a cover with no printed number, body numbering starting at 1, chapter openings at Heading 1, facing pages and landscape tables that return to portrait. The guide could define the rules. The author would confirm the actual boundaries. Text, logos and header/footer stories would remain in the document or template.
2. The difficult case is a chapter opener with different geometry. A distinct first-page header can often use the existing section. Different margins may require another section with a stable content boundary. We should establish what survives editing and DOCX exchange before promising either automatic section creation or persistent rule bindings.
3. The proposed v2 core does not authorize a reader to silently ignore a page system. A future extension would need an explicit compatibility decision before it could carry structural instructions.

## 6. Compatibility and safe application

1. Preserve v1 reading. A v1 reader can ignore an unknown optional field, so an old reader could otherwise report success after dropping important formatting. Use v2 for guides that depend on the new semantics. An unsupported major version fails before opening a companion or editing a document. Never down-convert by silently discarding information.
2. Keep loading offline and bounded. Reject duplicate keys, malformed objects, incompatible choices and invalid references. Resolve a companion only inside the guide folder and the caller’s authorized scope. Distinguish invalid data from a valid feature the current editor cannot apply.
3. Allow a user or automated caller to select a subset. When theme components are excluded, resolve linked styles against the destination’s corresponding components. Preserve explicit colors and typefaces. Keep direct formatting by default. Report unmapped roles, substitutions and indirect changes through inheritance or theme links. Decline a selection with no applicable changes.
4. Export the selected roles and required reference data. Saving Body Text alone does not add Normal. A guide contains no selection state, document text or local section identifiers. Warn before an export would drop another medium’s data. Applying a confirmed plan should be one undoable operation.

## 7. Review and evidence

1. The local WordCraft prototype exercised single-file themes, separate Normal and Body Text, paragraph settings and selective load/save. In one saved DOCX, applying only Body Text changed one of 167 style definitions and left the theme part byte-identical. This is evidence for the workflow. The proposed v2 reader and page features have not been implemented.
2. Before implementation, ask the WordCraft, DeckCraft and shared-library maintainers whether the two theme sources are acceptable, how `bodyText` should map to slide placeholders, and whether page-only guides should be part of v2. Would they keep structural rules in a separate RFC, include them here, or leave them to templates?
3. Before declaring support, publish a field reference and compatible and incompatible examples. Verify equivalent inline and companion themes, mixed page and slide sizes, preservation of destination themes, partial exports, page-only application to one section, and explicit diagnostics in editors that cannot apply the selected part. Validate both through automation and through the editors.
4. The shared color picker, font installation, template contents and automatic rewriting of section boundaries remain separate work. The [earlier review](https://github.com/storytold/artcraft/issues/2182#issuecomment-7549701799) and [single-file discussion](https://github.com/storytold/artcraft/issues/2182#issuecomment-7656102882) give the background.
