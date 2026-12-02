# 🎨 CSS Conventions

## 📖 Overview

These conventions establish a reusable stylesheet baseline for consistent visual presentation, maintainable selectors, responsive layouts, and application integration.

## 📋 Source and Interpretation

The XML contains no CSS-specific section. Only the global `RIGHT_MARGIN=100` setting (line 2) supplies a scheme-wide baseline. All CSS-specific recommendations are proposed extensions, not inferred formatter settings.

Throughout this document, **Source-derived** denotes an explicit exported setting (or its interpreted formatter behavior). **Recommended** denotes a proposed extension of the Rules of Engagement, not a setting established by the XML. Preserve existing public contracts and intentional formatting when modifying existing applications.

---

## 🎨 Formatting and Whitespace

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Global preferred margin | 100 characters | Source-derived |
| Indentation | Four spaces per nesting level | Recommended |
| Rule braces | Allman style, consistent with C-family preferences | Recommended |
| Declarations | One property per line | Recommended |
| Colon spacing | `color: #ffffff;` | Recommended |
| Semicolons | Terminate each declaration, including the final one | Recommended |
| Selector lists | One selector per line when multiline | Recommended |
| Function arguments | Use spaced arguments where valid: `var( --panel-gap )` | Recommended |
| Property names | Lowercase standard properties; preserve custom-property names | Recommended |
| Commas | Space after commas in value lists | Recommended |
| Blank lines | Separate rule blocks logically | Recommended |

---

## 🏛️ Representative Example

The following illustrative example combines the source-derived preferences with the recommended conventions. It is not a formatter-generated acceptance test.

```css
:root
{
    --panel-gap: 1rem;
    --panel-border: #cccccc;
}

.budget-panel
{
    display: grid;
    gap: var( --panel-gap );
    padding: 1rem;
    border: 1px solid var( --panel-border );
}

.budget-panel button:focus-visible
{
    outline: 2px solid currentColor;
    outline-offset: 2px;
}

@media (min-width: 48rem)
{
    .budget-panel
    {
        grid-template-columns: 1fr 1fr;
    }
}
```

---

## 📁 Source-File Organization

**Recommended.** Group stylesheet sections by tokens, foundational elements, layouts, components, utilities, and responsive rules. Preserve cascade order, layers, import order, and framework integration. Use separate files when they improve maintainability.

---

## 🏷️ Naming Conventions

**Recommended.** Use descriptive kebab-case selectors and custom properties, such as `.budget-panel` and `--panel-gap`. Preserve case-sensitive selectors, keyframe names, custom properties, and existing public styling hooks. Use consistent component naming without mandating a new methodology.

---

## 🏗️ Stylesheet Architecture

**Recommended.** Keep selectors scoped to their responsibilities. Prefer reusable custom properties for shared spacing and color values. Avoid excessive specificity, unnecessary nesting, duplicated declarations, and indiscriminate `!important`. Preserve cascade and inheritance semantics.

---

## 📚 Documentation Conventions

**Recommended.** Use `/* ... */` comments for section headers, compatibility constraints, and non-obvious layout decisions. Preserve existing license notices and comments. Document design tokens when their purpose is not obvious.

---

## 📱 Responsive Design

**Recommended.** Use flexible layouts and content-driven breakpoints. Prefer Grid and Flexbox where appropriate. Use relative units when they support accessibility and scalable layout. Preserve existing responsive behavior.

---

## ♿ Accessibility

**Recommended.** Maintain sufficient contrast, visible keyboard focus, appropriate text scaling, and reduced-motion alternatives when animation is used. Avoid communicating essential state through color alone.

---

## 🛡️ Functional Preservation

**Recommended.** Do not rename selectors, reorder conflicting declarations, remove fallback declarations, or rewrite shorthand properties without checking their effect. Validate CSS syntax and compare affected layouts before and after modifications.

---

## ✅ Implementation Audit Checklist

- [ ] Apply the source-derived formatting and naming preferences.
- [ ] Review recommended conventions against the existing project architecture.
- [ ] Preserve established public interfaces, comments, and functional behavior.
- [ ] Verify syntax and applicable language-specific tooling.
- [ ] Avoid unnecessary reformatting, normalization, and unrelated changes.
- [ ] Document any deliberate deviations and unverified assumptions.

## 🏁 Summary

These conventions establish a reusable baseline for consistent, maintainable development. The original XML remains the authority for exported formatter settings; recommended extensions require project adoption.

---

## 📎 Source Configuration Reference

Exact option names and values are retained below for verification. Duplicate identical blocks are listed once.

```xml
<option name="RIGHT_MARGIN" value="100" />

```
