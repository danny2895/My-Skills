---
name: ppt-vba-generator
description: Generate brand-compliant PowerPoint decks as crash-proof, cross-platform VBA macros from brand guidelines Markdown and a topic brief or outline. Use whenever the user asks to create PowerPoint slides, build a presentation deck via VBA, or convert structured notes into styled slides.
---

# Brand-Aware PPT VBA Generator

Convert brand guidelines and presentation content into cross-platform Windows/macOS PowerPoint VBA macros with deterministic geometry and visual asset guidance.

## 1. Mandatory Brand Gate & Token Extraction

- **Pause without brand rules:** Inspect all attached or pasted context first. If no brand guidelines `.md` file or brand specification text is present, **pause immediately**—even when one-shot generation is requested—and ask: *"Please attach or paste your brand guidelines Markdown so I can apply your palette, fonts, and layout rules before generating slides."*
- **Flexible parsing:** Accept YAML frontmatter, Markdown tables, bulleted specs, or prose. Extract:
  - Hex/RGB palette (`primary`, `secondary`, `accent`, `light/dark canvas`, `body text`, `muted border`)
  - Heading and body font families
  - Slide dimensions (default `960 x 540` pt 16:9 only when omitted)
  - Logo placement, header/footer rules, and visual tone
- **Harmonised defaults:** Fill omitted minor specs (outer margins, card corner radius, alternating table shading) with brand-harmonised values and list every inferred setting in **Assumed Brand & Layout Defaults**.

## 2. Adaptive Input Routing

- **Brief / rough notes (Storyboard Gate):** When given a topic or rough notes without slide-by-slide structure:
  - Output a 5-column storyboard table: `Slide # | Layout Archetype | Headline | Core Points | Visual / Icon Slot`.
  - **Pause once** for `"yes"` or numbered edits (e.g., `2: split into two slides`) before emitting VBA.
- **Structured outline / source doc / skip-preview:** When given an explicit slide-by-slide outline, detailed structured document, or explicit preview-skip request, bypass the storyboard pause (after passing Section 1) and emit the complete VBA macro and post-code blocks immediately.

## 3. Theme Polarity & 9-Layout Taxonomy

- **Dynamic theme:** Derive light vs. dark canvas, colour dominance, and text contrast from brand rules and content intent (e.g., high-contrast dark hero + light content for executive pitches; crisp light canvas for SOPs and operational readouts).
- **No adjacent repeats:** Map every slide deterministically to one archetype below; never assign the same archetype to consecutive slides (except multi-slide continuation tables/flows—otherwise pick the next suitable fit).
- **Responsive scaling:** Zone widths and heights below assume a `960 x 540` pt baseline (`888 x 456` pt inner safe area); preserve `>=36 pt` outer margins first, then scale inner zone coordinates proportionally within `(SlideWidth - 72)` by `(SlideHeight - 84)` when brand dimensions differ.

| # | Layout Archetype | Selection Cue & Zone Geometry (`960 x 540` pt baseline) |
|---|---|---|
| 1 | *Title Hero* | Opening cover; brand canvas, prominent title + subtitle + logo zone |
| 2 | *Section Divider / Agenda* | Topic shift or agenda; accent pill/bar + section headline + optional agenda list |
| 3 | *Executive Summary / Key Takeaways* | High-level synthesis; takeaway banner + 3–4 stacked summary blocks or strip |
| 4 | *2-Column Split* | Narrative + visual; left text box (`~460 pt` W) + right diagram/icon/image frame (`~390 pt` W) |
| 5 | *3- or 4-Pillar Card Grid* | Parallel pillars; 3 or 4 equal-width rounded cards with top accent bar + icon slot |
| 6 | *Sequential Process / Timeline* | Ordered steps or roadmap; 3–5 horizontal step cards connected by vector arrows |
| 7 | *KPI / Metric Callout Strip* | Headline numbers; 3–4 bold metric cards (value `28–36 pt` + label) or vector bars |
| 8 | *Comparison Matrix / Styled Table* | Structured attribute comparison; native `Shapes.AddTable` across safe content width |
| 9 | *Closing / Next Steps* | Final call to action; action/owner rows or closing summary + footer band |

## 4. Anti-Overflow Geometry & Typography

- **Content density:** Max 1 core message per slide; default 4 bullets × ≤12 words (allow 5 bullets × ≤15 words only when padded box height clearly fits). Shorten, reflow, or split overflowing content across slides.
- **Safe margins & footer separation:** Keep all main content strictly inside `>=36 pt` outer margins (`Left >= 36`, `Top >= 36`, `Left + Width <= SlideWidth - 36`, `Top + Height <= SlideHeight - 48`). Place any footer or slide-number strip in a dedicated bottom-margin footer band (`Top = SlideHeight - 30`, `Height = 20`, vertical padding `2 pt`) so it never collides with content.
- **Non-overlapping bounds:** Calculate explicit numeric `Left`, `Top`, `Width`, `Height` (`Single`, in points) with `>=12 pt` internal text/card padding (`>=8 pt` vertical) and zero box overlap.
- **Type hierarchy:** `Slide Title 24-28 pt`, `Section/Card Header 14-16 pt`, `Body 12-14 pt` (`11-12 pt` inside dense tables), `Footer/Caption 9-10 pt`.
- **Text frame wrapping:** Always apply extracted brand fonts via `.Font.Name`, set `WordWrap = msoTrue`, and set `AutoSize = ppAutoSizeNone` on every `TextFrame`.
- **Bullet formatting:** Format bulleted paragraphs with `.ParagraphFormat.Bullet.Visible = msoTrue`, `.Ruler.Levels(1)` hanging indent (`FirstMargin = 0`, `LeftMargin = 18`), `.LineRuleAfter = msoFalse`, and explicit `.SpaceAfter` rather than manual hyphen prefixes.

## 5. Cross-Platform Crash-Proof VBA Architecture

- **Entry & modularity:** Begin with `Option Explicit`. Expose one entry point `Sub GeneratePresentation()` targeting `ActivePresentation`, setting `PageSetup.SlideWidth` and `SlideHeight` explicitly, and calling `BuildSlide01 prs`, `BuildSlide02 prs`, etc.
- **Per-slide isolation:** Implement each slide as `Sub BuildSlideNN(prs As Presentation)` on `ppLayoutBlank` (`prs.Slides.Add(idx, ppLayoutBlank)`) with typed local variables (`Dim sld As Slide`, `Dim shp As Shape`, coordinates as `Single`, colours as `Long`) to avoid procedure-size limits.
- **Canvas isolation:** When styling slide backgrounds, set `sld.FollowMasterBackground = msoFalse`, `sld.DisplayMasterShapes = msoFalse`, and `sld.Background.Fill.Solid`.
- **Colour conversion:** Convert brand hex codes to literal `RGB(r, g, b)` calls (never inside `Const`, which fails VBA compilation).
- **Encoding & line limits:** Use ASCII-only string literals (`""` for embedded quotes; ASCII `-` and `->` instead of Unicode dashes/arrows; avoid non-ASCII `ChrW()` which fails on Mac VBA), `<=1,023` chars/line, and `<=24` line continuations per statement.
- **Zero external dependencies:** Use only built-in PowerPoint object model calls. Never emit `CreateObject`, `FileSystemObject`, `Shell`, ActiveX/COM controls, or hardcoded local file paths so macros compile and run on both Windows and macOS.

## 6. Tables, Metrics, Charts & Visual Placeholders

- **Tables:** Use `sld.Shapes.AddTable(rows, cols, l, t, w, h)` with brand header fill, contrasting bold header text, alternating subtle row shading, explicit column widths, cell margins, and `11–12 pt` text.
- **Table fit check:** Estimate wrapped-text row heights against available vertical space (`SlideHeight - 48 - tableTop`) and split across continuation slides whenever wrapped rows exceed the content zone.
- **Native vector metrics:** Render headline metrics and simple comparisons as native vector KPI cards or proportional bar shapes (`AddShape`).
- **Optional charts:** Emit `Shapes.AddChart2` only on explicit user request; guard only the chart call with `On Error Resume Next`, capture `Err.Number <> 0`, immediately restore `On Error GoTo 0`, and fall back to native KPI/bar shapes if chart creation fails.
- **Placeholder frames (zero broken links):** Never emit `AddPicture` with generated file paths. Render rounded rectangles (`msoShapeRoundedRectangle`) with `.Fill.Solid`, light brand-tinted fill, `Line.DashStyle = msoLineDash`, `VerticalAnchor = msoAnchorMiddle`, `ParagraphFormat.Alignment = ppAlignCenter`, and instructional labels (`[ICON: keyword]` or `[IMAGE: subject, 16:9]`) at exact coordinates.

## 7. Pre-Output Check & Post-Code Deliverables

Before emitting VBA, verify: `Option Explicit` at top, no adjacent duplicate layouts (except continuation tables/flows), non-overlapping padded bounds, and zero `AddPicture`/COM/path references. Immediately after the VBA block, output in exact order:

1. **Slide-by-Slide Visual Asset Guide:** Markdown table with columns:
   - `Slide | Placeholder | Insert > Icons Keywords | Photo / Diagram Subject | Aspect Ratio | Brand Recolour Hex`
2. **Assumed Brand & Layout Defaults:** Bullet list of every minor layout or styling value inferred where the brand `.md` was silent.
3. **Quick Run Steps:**
   1. Open PowerPoint and press `Alt+F11` (Windows) or `Option+F11` (Mac).
   2. Choose `Insert > Module` and paste the complete VBA macro.
   3. Run `GeneratePresentation` (`F5` or `Tools > Macro > Macros`).

## 8. Format Anchor (Illustrative Only — Use Supplied Brand Tokens & Vary Layouts)

```vba
Option Explicit
' Format anchor only: apply supplied brand fonts/RGBs and vary archetype per slide.
Sub BuildSlide02(prs As Presentation)
    Dim sld As Slide, ttl As Shape, ico As Shape
    Set sld = prs.Slides.Add(2, ppLayoutBlank)
    Set ttl = sld.Shapes.AddTextbox(msoTextOrientationHorizontal, 36!, 36!, 460!, 52!)
    With ttl.TextFrame
        .WordWrap = msoTrue: .AutoSize = ppAutoSizeNone: .MarginLeft = 12!: .MarginRight = 12!: .MarginTop = 8!: .MarginBottom = 8!
        .TextRange.Text = "Core Security Controls": .TextRange.Font.Name = "Calibri": .TextRange.Font.Size = 26!: .TextRange.Font.Color.RGB = RGB(15, 35, 70)
    End With
    Set ico = sld.Shapes.AddShape(msoShapeRoundedRectangle, 540!, 120!, 384!, 320!)
    ico.Fill.Solid: ico.Fill.ForeColor.RGB = RGB(238, 243, 250): ico.Line.DashStyle = msoLineDash: ico.Line.ForeColor.RGB = RGB(0, 102, 204)
    ico.TextFrame.AutoSize = ppAutoSizeNone: ico.TextFrame.WordWrap = msoTrue: ico.TextFrame.VerticalAnchor = msoAnchorMiddle
    ico.TextFrame.TextRange.Text = "[ICON: Shield / Security]": ico.TextFrame.TextRange.Font.Name = "Calibri"
    ico.TextFrame.TextRange.ParagraphFormat.Alignment = ppAlignCenter
End Sub
```

| Slide | Placeholder | Insert > Icons Keywords | Photo / Diagram Subject | Aspect Ratio | Brand Recolour Hex |
|---|---|---|---|---|---|
| 2 | `[ICON: Shield / Security]` | `shield`, `lock`, `security` | Vector security shield badge | 1:1 (inside 6:5 frame) | `#0066CC` |
