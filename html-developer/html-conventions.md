# 🌐 HTML Conventions

## 📖 Overview

These conventions establish a maintainable HTML authoring baseline for application pages, semantic markup, accessibility, and integration with CSS and JavaScript.

## 📋 Source and Interpretation

`RIGHT_MARGIN=100` at scheme level and `SOFT_MARGINS=100` in `codeStyleSettings language="HTML"` (XML lines 2 and 112–114). No other explicit HTML formatting settings are present. All other rules in this document are proposed extensions.

Throughout this document, **Source-derived** denotes an explicit exported setting (or its interpreted formatter behavior). **Recommended** denotes a proposed extension of the Rules of Engagement, not a setting established by the XML. Preserve existing public contracts and intentional formatting when modifying existing applications.

---

## 🎨 Formatting and Whitespace

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Global preferred margin | 100 characters | Source-derived |
| HTML soft margin | 100 characters | Source-derived |
| Indentation | Four spaces per nesting level | Recommended |
| Tag and attribute names | Lowercase for HTML elements | Recommended |
| Attribute values | Double quotes | Recommended |
| Attribute assignments | `class="budget-panel"` | Recommended |
| Nested elements | Align closing tags with opening tags | Recommended |
| Long attributes | Wrap attributes on separate lines when useful | Recommended |
| Void elements | Use HTML syntax, e.g. `<input>` | Recommended |
| Whitespace-sensitive content | Preserve meaningful whitespace | Recommended |

---

## 🏛️ Representative Example

The following illustrative example combines the source-derived preferences with the recommended conventions. It is not a formatter-generated acceptance test.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Budget Execution</title>
        <link rel="stylesheet" href="styles.css">
        <script src="app.js" defer></script>
    </head>
    <body>
        <main class="budget-panel">
            <h1>Budget Execution</h1>
            <form method="get">
                <label for="fiscal-year">Fiscal year</label>
                <input id="fiscal-year" name="fiscalyear" type="number" required>
                <button type="submit">Retrieve</button>
            </form>
        </main>
    </body>
</html>
```

---

## 📁 Source-File Organization

**Recommended.** Include the HTML doctype, root language, head metadata, page title, stylesheet references, and body content. Use external CSS and JavaScript files where appropriate. Preserve template-engine directives and framework-specific markup.

---

## 🏷️ Naming Conventions

**Recommended.** Use descriptive kebab-case classes and IDs such as `budget-panel` and `fiscal-year`. Use unique IDs and stable hooks for scripts, forms, and accessibility references. Preserve existing identifiers when they form an application contract.

---

## 🏗️ Semantic Structure

**Recommended.** Use semantic elements such as `header`, `nav`, `main`, `section`, and `footer` when appropriate. Maintain logical heading hierarchy. Use buttons for actions and anchors for navigation. Avoid unnecessary wrapper elements.

---

## 📚 Documentation Conventions

**Recommended.** Use HTML comments to describe non-obvious template regions and integration requirements. Preserve source headers where applicable. Avoid comments that merely repeat tag names or expose sensitive implementation information.

---

## ♿ Accessibility

**Recommended.** Provide useful alternative text, associated labels, keyboard-operable controls, meaningful link text, and visible focus. Prefer native semantic controls before adding ARIA. Preserve reading order and avoid redundant ARIA attributes.

---

## 🛡️ Security and Validation

**Recommended.** Escape untrusted output using the template engine or framework. Avoid inline executable event handlers where practical. Use safe DOM APIs and validate form input on the server as well as the client. Do not embed secrets in markup.

---

## 🔄 Application Integration

**Recommended.** Preserve existing IDs, classes, data attributes, form names, asset paths, and JavaScript event contracts. Do not change whitespace in `pre`, `textarea`, inline text, or template constructs when it would alter output.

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
<codeStyleSettings language="HTML">
    <option name="SOFT_MARGINS" value="100" />
  </codeStyleSettings>
```
