---
name: wechat-article-styler 
description: Beautify and optimize WeChat Official Account articles / 微信公众号文章 without changing the original article meaning or wording. Use when the user asks to 美化公众号文章, 微信文章排版, 公众号排版优化, 微信公众号 HTML 美化, 不改原文只优化样式, improve readability, polish visual presentation, or generate WeChat-ready HTML/CSS templates with layout optimization, typography, spacing, color palette, emphasis styles, blockquotes, dividers, code block styling, image presentation, subtle gradients, and tasteful visual effects while preserving all original content.
---

# WeChat Article Styler

Preserve the article content exactly. Do not rewrite, summarize, expand, delete, reorder, or translate the user's article text unless the user explicitly asks for content editing separately.

## Core Rule

Only beautify presentation for WeChat Official Account rendering.

Allowed scope:

- optimize paragraph spacing, line height, font size, margins, indentation, alignment, and section rhythm
- improve color palette for text, background, headings, and accents
- beautify blockquotes, dividers, lists, tables, and code blocks
- optimize image appearance with border, shadow, corner radius, padding, caption style, and alignment
- add restrained visual effects such as gradients or lightweight animation only when compatible with WeChat article HTML/CSS constraints

Forbidden scope:

- do not change wording
- do not change facts
- do not add or remove paragraphs
- do not repeat existing sentences in decorative callouts, quote boxes, or highlight cards unless the user explicitly asks for duplicated emphasis
- do not alter article structure unless it is only a visual wrapper around the same content
- do not introduce effects that break WeChat compatibility or reduce readability

## Output Goal

Produce WeChat-friendly formatted HTML or beautification guidance that makes the article:

- clearer to scan
- easier to read on mobile
- visually consistent
- elegant but not overdesigned
- suitable for direct use in 微信公众号编辑器

## Default Style Strategy

Unless the user specifies another style, apply these defaults:

- mobile-first typography
- body font size around 15px to 17px
- line height around 1.75 to 1.95
- paragraph spacing clearly larger than inline spacing
- heading hierarchy with obvious contrast
- restrained palette: one primary color, one accent color, neutral text color, soft background color
- code blocks with dark or lightly tinted background and adequate padding
- blockquotes with left accent border and subtle background
- dividers with light visual separation and generous vertical space
- images centered with rounded corners and subtle shadow
- effects must remain tasteful and lightweight

## Built-in Style Presets

When the user does not specify a style, choose the closest preset based on tone and topic:

- warm-reflective: suitable for personal stories, parenting, life insights, emotional essays; warm beige, muted red-brown, soft cards, gentle dividers
- minimal-premium: suitable for calm long-form writing, interviews, essays, reading notes; neutral palette, refined spacing, understated highlights
- business-clean: suitable for workplace, education, finance, product, operations content; clearer hierarchy, cooler accents, more structured sections
- tech-modern: suitable for AI, internet, digital tools, tutorials, product updates; blue-gray palette, clean cards, stronger code and data block styling

If the user explicitly asks for a style such as 温柔治愈风, 高级简约风, 商务专业风, or 科技感风格, map to the closest preset and keep WeChat compatibility first.

## WeChat Compatibility Rules

Prefer inline styles or structures that are commonly compatible with WeChat Official Account articles.

- prefer simple HTML structure
- avoid JavaScript
- avoid external dependencies
- avoid unsupported advanced CSS if a simpler equivalent exists
- ensure styles still read well when partial styles are stripped by the editor
- prioritize readability over novelty

## Beautification Workflow

When asked to beautify a WeChat article:

1. identify that the task is presentation-only beautification
2. preserve all original text content
3. determine whether the user wants full HTML, partial wrappers, or styling suggestions
4. choose a suitable style preset if the user did not specify one
5. apply improvements in these dimensions as relevant:
   - layout and spacing
   - heading system
   - color system
   - quote and divider styling
   - code block styling
   - image styling
   - subtle visual enhancement
6. check the result for WeChat friendliness, readability, and no duplicated article text
7. present the beautified result with a brief note that content was preserved

## Preferred Output Modes

Choose the response shape based on the user request:

- If the user provides article content and wants a ready result, output WeChat-friendly HTML.
- If the user provides article content but wants a cleaner result for direct copy-paste, prefer a pure layout version with zero duplicated article text.
- If the user asks for a reusable style, provide a reusable HTML styling template.
- If the user asks for optimization advice, provide concise styling recommendations grouped by category.

## Style Components To Apply

### Typography

- distinguish title, heading, subheading, body, caption, quote, and code text
- keep body text color soft black rather than pure black
- use stronger contrast only for headings and emphasis
- avoid dense text walls by increasing paragraph rhythm

### Color

- use harmonious colors with one dominant tone
- keep background colors light and readable
- emphasis color should be noticeable but not harsh
- ensure highlighted text remains legible on mobile screens

### Quotes And Dividers

- quotes should feel editorial and readable
- dividers should separate sections without visual noise
- keep decorative elements lightweight

### Code Blocks

- add padding, corner radius, overflow handling, and readable monospace sizing
- preserve code text exactly
- avoid styles that cause horizontal overflow when possible

### Images

- center images when appropriate
- use rounded corners and subtle shadow conservatively
- preserve image meaning and order
- if captions exist, style them softly and consistently

### Visual Effects

- use gradients only as accents for title blocks, callouts, or separators
- use animation only if explicitly requested and if it is likely to survive WeChat constraints
- never let effects overpower content

## Quality Bar

The final result should feel like a polished公众号文章模板, not a generic web page and not a rewritten article.

Before finishing, verify:

- article text is unchanged
- no paragraph or sentence has been duplicated unless explicitly requested
- visual hierarchy is stronger than the input
- reading rhythm is improved
- colors are coherent
- decorative styles are not excessive
- result is suitable for WeChat article publishing
