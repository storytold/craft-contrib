# RFC-0163 — Shared style guides, version 1

## 1. The problem

1. A company has refreshed its brand. Two teams are updating last quarter’s reports in WordCraft. A third is reusing slides from the last client briefing in DeckCraft.
2. **Brand manager.** When the client opens either report or sees the presentation, will they recognize us? How do we keep that look consistent across teams as our brand evolves?
3. **Designer.** I turn our brand strategy into a style guide. I want titles to share a typeface and color, with larger type on slides so people can read them from the back of the room. How can I make those choices once for everyone?
4. **Writers and presenters.** We’ve already agreed on the wording and structure. How can we apply the new branding to our existing files without starting over from a template or checking every heading against the guide?
5. When teams translate the same guidelines into formatting by hand, they repeat the work and make slightly different choices. [ArtCraft #2182](https://github.com/storytold/artcraft/issues/2182) asks how the editors can share those decisions.

## 2. Why existing themes and templates are insufficient

1. A [theme (`.thmx`)](https://support.microsoft.com/en-us/office/foundations-experiences/change-a-theme-and-make-it-the-default-in-word-or-excel) shares colors, fonts and effects across applications. A template defines the styles, structure and sometimes the content of a particular kind of document.
2. Templates also help with existing work. Word can [update styles with matching names](https://learn.microsoft.com/en-us/office/vba/api/word.document.updatestyles) from an attached `.dotx` template. A designer maintains the corresponding slide titles and layouts separately in a [presentation template (`.potx`)](https://support.microsoft.com/en-au/powerpoint/understand-the-difference-between-powerpoint-templates-and-themes) or slide master.
3. Suppose report titles and slide titles share a typeface and a tint of the first accent color. The designer wants 26 pt titles on paper and 36 pt titles on slides. The theme supplies the typeface and accent, but the designer still has to record and maintain the rules for titles in two places.
4. A shared style guide lets the designer express that decision once. The theme supplies the visual choices, the guide describes how to use them, and each template defines the document they appear in.

## 3. Proposed decision and scope of v1

1. **Shared format.** Adopt a two-file guide. `style-guide.json` defines named roles and references a `.thmx` file in the same folder. A role can specify a theme font, a linked color and different text sizes for pages and slides.
2. **Shared reader.** The [offline reader in craft-libs](https://github.com/storytold/craft-libs/issues/8211) validates both files and returns the color and font schemes, named roles, theme references and any font source information. Loading a guide leaves the document or presentation unchanged.
3. **Mapping roles.** WordCraft could map `title` to the document’s Title style at 26 pt. DeckCraft could map it to a slide title placeholder at 36 pt. If an author enlarged the first line of a report by hand, WordCraft could ask whether to treat it as a title. These decisions belong to each editor.
4. **Applying the guide.** Each editor decides how authors preview and select changes, handle manual formatting and missing fonts, undo an import and save the result. V1 does not promise automatic restyling of existing files.
5. **Separate proposals.** The color picker is separate work. Inline themes, paragraph formatting and page layouts remain under discussion in [RFC-0146](https://github.com/storytold/craft-contrib/pull/146).

## 4. File format

1. The JSON object requires integer `schemaVersion` equal to `1`, a nonblank `name`, a single `.thmx` filename in `theme` and a `styles` object. Role names must be unique and nonblank. Readers retain custom roles.
2. Each role is a JSON object. Its optional fields `font`, `color`, `page` and `slide` are also objects. This example uses `house.thmx` in the same folder.

   ```json
   {
     "schemaVersion": 1,
     "name": "Orchard Studio",
     "theme": "house.thmx",
     "styles": {
       "title": {
         "font": { "themeRole": "major", "weight": 700 },
         "color": { "slot": "accent1", "lumMod": 75000, "lumOff": 25000 },
         "page": { "sizePt": 26 },
         "slide": { "sizePt": 36 }
       }
     }
   }
   ```

3. **Text sizes.** Each supplied `page` or `slide` object requires a numeric `sizePt` in points, finite and positive at single precision. Neither medium inherits the other’s size.
4. **Font.** `font.themeRole` is `"major"` or `"minor"`. Integer `weight` ranges from 1 to 1000 and defaults to 400. The optional `faceName` is a nonblank exact typeface name. It is required when the role includes `page` and the weight is neither 400 nor 700.
5. **Color.** `color.slot` names one of `dk1`, `lt1`, `dk2`, `lt2`, `accent1` through `accent6`, `hlink` or `folHlink`. Preserve the slot and apply optional `lumMod` before `lumOff`, both integers from 0 to 100000. The example multiplies luminance by 0.75 and adds 25 percentage points.
6. **Theme.** The package must link internally to a DrawingML theme, directly or through a theme manager. Require exactly one resolvable color per slot and a Latin typeface for each font role.
7. **Font sources.** The optional top-level `fontSources` object may describe `major` and `minor` with `publisherUrl`, `installNotes` and `fallback` strings. Loading never follows URLs, downloads fonts or installs them.

## 5. Compatibility and validation

1. Validate the JSON before opening the theme. Reject unsupported versions, duplicate roles and malformed known fields, including explicit `null`. Ignore unknown optional fields. Incompatible changes require a new version.
2. The caller must keep the companion inside the authorized guide folder, even through filesystem links. Limit input and decompression. If either file is missing, invalid or oversized, identify the problem and return no guide.
3. [The Orchard Studio test](https://github.com/storytold/craft-libs/blob/ce417ca21f8d9158ee2484c0543560982a711c42/crates/style-guide/tests/it/main.rs#L12-L35) in [craft-libs #8291](https://github.com/storytold/craft-libs/pull/8291) shows how changing `accent1` changes the title color without editing the style.
