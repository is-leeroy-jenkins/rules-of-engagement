# 🟨 JavaScript Conventions

## 📖 Overview

These conventions establish JavaScript formatting, module organization, object-oriented architecture, documentation, validation, state management, and error-handling standards.

## 📋 Source and Interpretation

`JSCodeStyleSettings` and `codeStyleSettings language="JavaScript"` (XML lines 27–39 and 115–169). Numeric wrap and brace settings are interpreted using conventional JetBrains meanings; exact output depends on the formatter version.

Throughout this document, **Source-derived** denotes an explicit exported setting (or its interpreted formatter behavior). **Recommended** denotes a proposed extension of the Rules of Engagement, not a setting established by the XML. Preserve existing public contracts and intentional formatting when modifying existing applications.

---

## 🎨 Formatting and Whitespace

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Preferred line margin | 100 characters | Source-derived |
| Indentation | Tabs; smart tabs; retain indentation on empty lines | Source-derived |
| Tab display width | Four columns | Recommended |
| Class, method and block braces | Allman style; opening braces on new lines | Source-derived |
| Function-expression braces | Opening brace on a new line | Source-derived |
| Continuation keywords | `else`, `catch`, `finally`, and trailing `while` on new lines | Source-derived |
| Function and control-flow parentheses | `fetch( query )`, `if( valid )` | Source-derived |
| General parentheses | `( value + 1 )` | Source-derived |
| Bracket spacing | `items[ index ]`, `[ 1, 2 ]` | Source-derived |
| Object literals | `{ name: value }` | Source-derived |
| Named imports | `import { fetchData } from "./client.js";` | Source-derived |
| Template interpolation | `${ value }` | Source-derived |
| Async arrow parameter spacing | `async( value ) =>` | Source-derived |
| Same-line brace spacing | No extra space before applicable opening block braces; Allman placement takes precedence | Source-derived |
| Call and declaration wrapping | Wrap as needed | Source-derived |
| Inheritance wrapping | Wrap extends list and keyword as needed | Source-derived |
| Binary and assignment wrapping | Wrap as needed; assignment sign starts continuation line | Source-derived |
| Chained calls | Wrap each chained call; group indents | Source-derived |
| Ternary operations | Wrap and align; signs on continuation lines | Source-derived |
| Array initializers | Wrap and align multiline elements | Source-derived |
| Object literal wrapping | Wrap properties according to configured wrap mode | Source-derived |
| Required braces | Always use braces for if, for, while and do-while | Source-derived |
| C-style comments | Reformat comment layout | Source-derived |
| Quotes and semicolons | Prefer single quotes for ordinary strings and explicit semicolons | Recommended |
| Empty delimiters | Prefer `( )` when supported by formatter | Recommended |

---

## 🏛️ Representative Example

The following illustrative example combines the source-derived preferences with the recommended conventions. It is not a formatter-generated acceptance test.

```javascript
/** Represents a provider-backed query service. */
class QueryService
{
	constructor( client )
	{
		this.client = client;
		this.query = null;
		this.result = null;
	}

	/**
	 * Executes a provider query.
	 * @param {string} query Nonblank query expression.
	 * @returns {Promise<object>} Provider response.
	 * @throws {TypeError} When the query is invalid.
	 */
	async fetch( query )
	{
		if( typeof query !== 'string' || query.trim( ).length === 0 )
		{
			throw new TypeError( 'A nonblank query is required.' );
		}

		this.query = query;
		this.result = await this.client.fetch( this.query );
		return this.result;
	}
}
```

---

## 📁 Source-File Organization

**Recommended.** Begin modules with an assembly/file header and meaningful summary. Place imports before declarations, shared constants and helpers before dependent classes, and exports where consistent with the existing module system. Preserve existing ES module or CommonJS contracts.

---

## 🏷️ Naming Conventions

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Classes | `WebFetcher` | Recommended |
| Methods | `fetchData` (camelCase) | Recommended |
| Parameters | `maxResults` | Recommended |
| Instance members | `this.query` | Recommended |
| Local variables | `_result` (underscore-prefixed camelCase, following C-family project style) | Recommended |
| Constants | `DEFAULT_TIMEOUT` | Recommended |
| Boolean identifiers | `isReady`, `hasResults` | Recommended |

The XML contains no JavaScript identifier naming rules. These names are proposed, not extracted.

---

## 🏗️ Class Architecture and Organization

**Recommended.** Encapsulate providers in dedicated classes. Declare fields before constructors when useful; follow with getters, setters, and operational methods. Use `extends` and `super( )` for shared behavior. Keep constructors focused on initialization; preserve existing APIs. Prefer composition where inheritance adds no meaningful value.

---

## 🔤 Types and Declarations

**Recommended.** Prefer `const` for bindings that are not reassigned and `let` for mutable bindings. Avoid `var` in new code unless required. Use JSDoc types to document public contracts; do not introduce TypeScript syntax into `.js` files. Distinguish `null` from `undefined`. Use strict equality when appropriate.

---

## 📚 Documentation Conventions

**Recommended.** Use JSDoc `@class`, `@param`, `@returns`, `@throws`, `@property`, and `@remarks` where supported by the chosen documentation tooling. Provide a meaningful summary and operational purpose. Preserve licensing and implementation comments. Do not document exceptions that cannot escape a method.

---

## 🛡️ Argument Validation

**Recommended.** Use the established guard infrastructure if available. Validate mandatory input and ranges before mutating state. Preserve valid `0` and `false`; do not use generic truthiness to reject all falsy values. Avoid revalidating trusted internal values.

---

## 🔄 Instance State and Provider Integration

**Recommended.** Assign validated operational arguments to `this` members before invoking wrapped providers. Retain relevant responses, avoid hard-coded credentials, and document whether an instance supports concurrent calls. Use `async` and `await` for actual asynchronous operations.

---

## 🚨 Exception Handling

**Recommended.** Use `try`, `catch`, and `finally` at meaningful operational boundaries. Preserve original errors with `throw error;` or a supported `cause` when wrapping. Use established logging and avoid undocumented fallback results. Never place a newline immediately after `return` or `throw` when an expression must follow: automatic semicolon insertion and grammar restrictions can change behavior.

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
<JSCodeStyleSettings version="0">
    <option name="SPACE_WITHIN_ARRAY_INITIALIZER_BRACKETS" value="true" />
    <option name="SPACE_BEFORE_FUNCTION_LEFT_PARENTH" value="false" />
    <option name="SPACE_BEFORE_CLASS_LBRACE" value="false" />
    <option name="REFORMAT_C_STYLE_COMMENTS" value="true" />
    <option name="OBJECT_LITERAL_WRAP" value="2" />
    <option name="SPACES_WITHIN_OBJECT_LITERAL_BRACES" value="true" />
    <option name="SPACES_WITHIN_IMPORTS" value="true" />
    <option name="USE_CHAINED_CALLS_GROUP_INDENTS" value="true" />
    <option name="SPACE_BEFORE_ASYNC_ARROW_LPAREN" value="false" />
    <option name="SPACES_WITHIN_INTERPOLATION_EXPRESSIONS" value="true" />
    <option name="FUNCTION_EXPRESSION_BRACE_STYLE" value="2" />
  </JSCodeStyleSettings>
<codeStyleSettings language="JavaScript">
    <option name="BRACE_STYLE" value="2" />
    <option name="CLASS_BRACE_STYLE" value="2" />
    <option name="METHOD_BRACE_STYLE" value="2" />
    <option name="ELSE_ON_NEW_LINE" value="true" />
    <option name="WHILE_ON_NEW_LINE" value="true" />
    <option name="CATCH_ON_NEW_LINE" value="true" />
    <option name="FINALLY_ON_NEW_LINE" value="true" />
    <option name="ALIGN_MULTILINE_TERNARY_OPERATION" value="true" />
    <option name="ALIGN_MULTILINE_ARRAY_INITIALIZER_EXPRESSION" value="true" />
    <option name="SPACE_WITHIN_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_METHOD_CALL_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_METHOD_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_IF_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_WHILE_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_FOR_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_CATCH_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_SWITCH_PARENTHESES" value="true" />
    <option name="SPACE_WITHIN_BRACKETS" value="true" />
    <option name="SPACE_BEFORE_IF_PARENTHESES" value="false" />
    <option name="SPACE_BEFORE_WHILE_PARENTHESES" value="false" />
    <option name="SPACE_BEFORE_FOR_PARENTHESES" value="false" />
    <option name="SPACE_BEFORE_CATCH_PARENTHESES" value="false" />
    <option name="SPACE_BEFORE_SWITCH_PARENTHESES" value="false" />
    <option name="SPACE_BEFORE_METHOD_LBRACE" value="false" />
    <option name="SPACE_BEFORE_IF_LBRACE" value="false" />
    <option name="SPACE_BEFORE_ELSE_LBRACE" value="false" />
    <option name="SPACE_BEFORE_WHILE_LBRACE" value="false" />
    <option name="SPACE_BEFORE_FOR_LBRACE" value="false" />
    <option name="SPACE_BEFORE_DO_LBRACE" value="false" />
    <option name="SPACE_BEFORE_SWITCH_LBRACE" value="false" />
    <option name="SPACE_BEFORE_TRY_LBRACE" value="false" />
    <option name="SPACE_BEFORE_CATCH_LBRACE" value="false" />
    <option name="SPACE_BEFORE_FINALLY_LBRACE" value="false" />
    <option name="CALL_PARAMETERS_WRAP" value="1" />
    <option name="METHOD_PARAMETERS_WRAP" value="1" />
    <option name="EXTENDS_LIST_WRAP" value="1" />
    <option name="EXTENDS_KEYWORD_WRAP" value="1" />
    <option name="METHOD_CALL_CHAIN_WRAP" value="2" />
    <option name="BINARY_OPERATION_WRAP" value="1" />
    <option name="TERNARY_OPERATION_WRAP" value="2" />
    <option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true" />
    <option name="ARRAY_INITIALIZER_WRAP" value="2" />
    <option name="ASSIGNMENT_WRAP" value="1" />
    <option name="PLACE_ASSIGNMENT_SIGN_ON_NEXT_LINE" value="true" />
    <option name="IF_BRACE_FORCE" value="3" />
    <option name="DOWHILE_BRACE_FORCE" value="3" />
    <option name="WHILE_BRACE_FORCE" value="3" />
    <option name="FOR_BRACE_FORCE" value="3" />
    <indentOptions>
      <option name="USE_TAB_CHARACTER" value="true" />
      <option name="SMART_TABS" value="true" />
      <option name="KEEP_INDENTS_ON_EMPTY_LINES" value="true" />
    </indentOptions>
  </codeStyleSettings>
```
