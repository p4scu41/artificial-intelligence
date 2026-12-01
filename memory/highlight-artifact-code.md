---
name: highlight-artifact-code
description: "Every code snippet in an artifact gets syntax highlighting (highlight.js from cdnjs, inline token colors for light and dark)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1de22c8e-d5fb-4818-8dcd-6f9b94f58225
  modified: 2026-12-01T17:30:34.573Z
---

Always syntax-highlight every code snippet (`<pre><code>`) in any artifact I build.

**Why:** the user asked for it after the ZML state lock artifact (2026-12-01); plain monospace snippets were harder to read.

**How to apply:** tag each block with its language (`class="language-php"`), load a pinned highlight.js from cdnjs (e.g. `11.9.0/highlight.min.js`), run `hljs.highlightElement` in a try block, and define `.hljs-*` token colors inline with `light-dark()` tokens, since artifact stylesheets can only come from Google Fonts. Inline `<code>` in prose stays plain.
