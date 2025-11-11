# Feature Documentation: Automatic `<figcaption>` for Markdown Images

## Overview
This document describes the implementation of a new feature for the VS Code extension: automatically rendering every Markdown image as a semantic HTML `<figure>` with a `<figcaption>` containing the image's alt text in the Markdown preview. This improves accessibility, semantic markup, and user experience.

## Motivation
- **Accessibility**: Alt text is always visible and associated with the image.
- **Semantic HTML**: Using `<figure>` and `<figcaption>` is best practice for images with captions.
- **Consistency**: All images with alt text are rendered with captions, matching documentation and blog standards.

## Technical Approach

### 1. Markdown-It Renderer Override
The extension overrides the default Markdown-It image renderer. Instead of rendering a plain `<img>`, it outputs:

```html
<figure class="markdown-figure">
  <img src="..." alt="...">
  <figcaption>...</figcaption>
</figure>
```
- If the image has no alt text, it falls back to the default `<img>` rendering.

### 2. Implementation Details

#### a. Extension Entry Point (`dist/extension.js`)
- The `plugin` function is registered via `extendMarkdownIt`.
- Inside `plugin`, the image renderer is replaced:

```javascript
md.renderer.rules.image = function(tokens, idx, options, env, self) {
  const token = tokens[idx];
  const altText = token.content;
  const attrs = token.attrs || [];
  const srcIndex = token.attrIndex('src');
  const src = srcIndex >= 0 && attrs[srcIndex] ? attrs[srcIndex][1] : '';
  const titleIndex = token.attrIndex('title');
  const title = titleIndex >= 0 && attrs[titleIndex] ? attrs[titleIndex][1] : '';

  // HTML escaping helper
  const escapeHtml = str => str
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');

  if (altText) {
    let imgTag = '<img';
    imgTag += ` src="${escapeHtml(src)}"`;
    imgTag += ` alt="${escapeHtml(altText)}"`;
    if (title) {
      imgTag += ` title="${escapeHtml(title)}"`;
    }
    imgTag += '>';

    return `<figure class="markdown-figure">
      ${imgTag}
      <figcaption>${escapeHtml(altText)}</figcaption>
    </figure>`;
  }
  return self.renderToken(tokens, idx, options);
};
```

#### b. Styling (`dist/base.css`)
- New CSS rules for semantic layout and visual clarity:

```css
.github-markdown-body figure.markdown-figure {
  margin: 16px 0;
  text-align: center;
}
.github-markdown-body figure.markdown-figure img {
  display: block;
  margin: 0 auto;
  max-width: 100%;
}
.github-markdown-body figure.markdown-figure figcaption {
  display: block;
  margin-top: 8px;
  color: var(--fgColor-muted);
  font-size: 13px;
  font-style: italic;
  text-align: center;
  line-height: 1.5;
}
```

### 3. Result
- All Markdown images with alt text are rendered as `<figure><img><figcaption></figure>` in the preview.
- The caption is always visible, styled to match GitHub's theme.
- No JavaScript injection or DOM mutation is required; the HTML is generated at render time.

## Example

Markdown:
```markdown
![A beautiful sunset](sunset.jpg)
```

Preview HTML:
```html
<figure class="markdown-figure">
  <img src="sunset.jpg" alt="A beautiful sunset">
  <figcaption>A beautiful sunset</figcaption>
</figure>
```

## Code Changes Summary
- Modified: `dist/extension.js` (Markdown-It image renderer override)
- Modified: `dist/base.css` (figure/figcaption styling)

## Compatibility
- No breaking changes for users who do not use alt text.
- Works with all Markdown files in the VS Code preview.
- Follows GitHub's color theme and adapts to light/dark modes.

## Further Improvements
- Optionally allow users to disable/enable this feature via extension settings.
- Support for custom caption styling via user CSS.
- Extend to support image titles as secondary captions if desired.

---
**Author:** [Your Name]
**Date:** 2025-11-11
