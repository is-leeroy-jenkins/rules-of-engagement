# ⚙️ C++ Conventions

## 📖 Overview

These conventions establish C++ formatting, identifier naming, object-oriented architecture, type declarations, documentation, validation, and resource ownership.

## 📋 Source and Interpretation

`Objective-C`, `Objective-C-extensions`, and `codeStyleSettings language="ObjectiveC"` (XML lines 40–87 and 170–197). These are JetBrains C-family configuration sections used here as the basis for C++ conventions; actual application to C++ depends on the IDE/plugin. The two naming-rule blocks are identical and are consolidated. Numeric settings are interpreted, not verified by running an IDE formatter.

Throughout this document, **Source-derived** denotes an explicit exported setting (or its interpreted formatter behavior). **Recommended** denotes a proposed extension of the Rules of Engagement, not a setting established by the XML. Preserve existing public contracts and intentional formatting when modifying existing applications.

---

## 🎨 Formatting and Whitespace

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Preferred margin | 100 characters | Source-derived |
| Indentation | Tabs, smart tabs, indentation retained on empty lines | Source-derived |
| Label indentation | 4 columns | Source-derived |
| Tab display width | 4 columns | Recommended |
| Namespace, class, function and block braces | Allman style | Source-derived |
| Continuation keywords | `else`, trailing `while`, `catch` on new lines | Source-derived |
| Preprocessor directives | Indent directives as code | Source-derived |
| Blank lines | Retain zero extra blank lines in declarations and code; up to one before closing brace | Source-derived |
| Field separation | One blank line around fields, including interface fields | Source-derived |
| Chained calls | Wrap as needed | Source-derived |
| Binary expressions | Configured wrap mode 2 (wrap always when applicable) | Source-derived |
| Array initializers | Opening and closing braces on new lines | Source-derived |
| Assignment wrapping | Assignment sign on continuation line | Source-derived |
| Control-flow braces | Always use braces for if, for, while and do-while | Source-derived |
| Enumerators | Configured wrap mode 2 | Source-derived |
| Template declarations | No forced template/function declaration wrap | Source-derived |
| Constructor initializer lists | New line before colon | Source-derived |
| Parenthesis and bracket spacing | `fetch( value )`, `items[ index ]` | Recommended |
| Operator spacing | `count = value + 1;` | Recommended |

---

## 🏛️ Representative Example

The following illustrative example combines the source-derived preferences with the recommended conventions. It is not a formatter-generated acceptance test.

```cpp
#include <stdexcept>

namespace budget
{
	enum class Provider
	{
		SQLite,
		SqlServer
	};

	class BudgetAdapter
	{
	private:
		Provider provider;

	public:
		explicit BudgetAdapter( Provider _source )
			: provider( _source )
		{
		}

		/** @brief Returns the configured provider. */
		Provider get_provider( ) const noexcept
		{
			return provider;
		}

		/** @brief Updates the configured provider. */
		void set_provider( Provider _source )
		{
			if( _source != Provider::SQLite && _source != Provider::SqlServer )
			{
				throw std::invalid_argument( "Unsupported provider." );
			}
			provider = _source;
		}
	};
}
```

---

## 📁 Source-File Organization

**Recommended.** Preserve file headers and copyright notices. Separate declarations into headers (`.h`, `.hpp`) and definitions into `.cpp` files as appropriate. Use include guards or `#pragma once` according to project policy. Group includes logically and avoid unnecessary dependencies.

---

## 🏷️ Naming Conventions

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Namespace | `budget` (lowercase) | Source-derived |
| Macro | `DEFAULT_TIMEOUT` (SCREAMING_SNAKE_CASE) | Source-derived |
| Class | `BudgetAdapter` (PascalCase) | Source-derived |
| Struct | `BudgetRecord` (PascalCase) | Source-derived |
| Enum and enumerator | `Provider`, `SqlServer` (PascalCase) | Source-derived |
| Typedef and union | `BudgetValue` (PascalCase) | Source-derived |
| Class and struct member functions | `create_adapter` (snake_case) | Source-derived |
| Class and struct member fields | `command_text` (snake_case) | Source-derived |
| Global function and variable | `CreateAdapter`, `DefaultTimeout` (PascalCase) | Source-derived |
| Parameter and local variable | XML requests `_` prefix plus lowercase, e.g. `_source`, `_result` | Source-derived |

**C++ identifier safety:** Do not create double-underscore names or names beginning with an underscore followed by an uppercase letter. Do not use leading underscores for names in the global namespace. The configured parameter/local rule applies to ordinary function scope. The XML does not request snake_case for parameters or locals; do not silently substitute it.

---

## 🏗️ Class Architecture and Organization

**Recommended.** Use classes for encapsulated behavior and structs for appropriate value-oriented records. Declare fields and public interfaces clearly. Use constructor initializer lists and base initialization. Use abstract interfaces where required and mark overrides explicitly. Preserve existing class member ordering and visibility.

---

## 🔤 Types and Declarations

**Recommended.** Use explicit public parameter and return types, `const` where appropriate, scoped enumerations for new finite value sets, and standard-library containers. Use `auto` when the inferred type is evident. Distinguish owning pointers from borrowed references. Avoid unnecessary casts and unchecked narrowing.

---

## 📚 Documentation Conventions

**Recommended.** Use Doxygen-compatible comments with `@brief`, `@param`, `@return`, `@throws` and `@tparam` where applicable. Document ownership, lifetime, preconditions, and failure contracts. Preserve existing comments and file headers.

---

## 🛡️ Argument Validation

**Recommended.** Validate mandatory operational arguments at public boundaries using established guard infrastructure. Reject invalid ranges and null pointers when forbidden. Preserve valid zero and false values. Avoid redundant checks and conversions.

---

## 🔄 Instance State and Provider Integration

**Recommended.** Assign validated operational values to corresponding snake_case fields before invoking wrapped providers where the architecture requires retention. Use typed provider interfaces, centralized configuration, and clear ownership. Avoid retaining references beyond their valid lifetime.

---

## 🚨 Exception Handling

**Recommended.** Catch exceptions by const reference where appropriate. Use established reporting infrastructure and `throw;` to preserve the active exception. Document actual propagated errors. Do not allow exceptions to escape destructors intended to be nonthrowing.

---

## ♻️ Resource Management

**Recommended.** Prefer RAII, standard containers, and smart pointers with explicit ownership semantics. Prefer automatic storage or `std::unique_ptr` for exclusive ownership and `std::shared_ptr` only for genuine shared ownership. Avoid unnecessary raw allocation and manual cleanup. Follow the Rule of Zero where appropriate.

---

## 🔎 Build and Static Analysis

**Recommended.** Verify compiler compatibility, warnings, and tests. Use clang-format and clang-tidy only with settings compatible with the adopted conventions. Do not assume all JetBrains preferences map directly to those tools.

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
<Objective-C>
    <option name="INDENT_DIRECTIVE_AS_CODE" value="true" />
    <option name="NAMESPACE_BRACE_PLACEMENT" value="2" />
    <option name="FUNCTION_BRACE_PLACEMENT" value="2" />
    <option name="BLOCK_BRACE_PLACEMENT" value="2" />
    <option name="TEMPLATE_DECLARATION_FUNCTION_WRAP" value="0" />
    <option name="CLASS_CONSTRUCTOR_INIT_LIST_NEW_LINE_BEFORE_COLON" value="1" />
  </Objective-C>
<Objective-C-extensions>
    <rules>
      <rule entity="NAMESPACE" visibility="ANY" specifier="ANY" prefix="" style="LOWERCASE" suffix="" />
      <rule entity="MACRO" visibility="ANY" specifier="ANY" prefix="" style="SCREAMING_SNAKE_CASE" suffix="" />
      <rule entity="CLASS" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="STRUCT" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="ENUM" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="ENUMERATOR" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="TYPEDEF" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="UNION" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="CLASS_MEMBER_FUNCTION" visibility="ANY" specifier="ANY" prefix="" style="SNAKE_CASE" suffix="" />
      <rule entity="STRUCT_MEMBER_FUNCTION" visibility="ANY" specifier="ANY" prefix="" style="SNAKE_CASE" suffix="" />
      <rule entity="CLASS_MEMBER_FIELD" visibility="ANY" specifier="ANY" prefix="" style="SNAKE_CASE" suffix="" />
      <rule entity="STRUCT_MEMBER_FIELD" visibility="ANY" specifier="ANY" prefix="" style="SNAKE_CASE" suffix="" />
      <rule entity="GLOBAL_FUNCTION" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="GLOBAL_VARIABLE" visibility="ANY" specifier="ANY" prefix="" style="PASCAL_CASE" suffix="" />
      <rule entity="PARAMETER" visibility="ANY" specifier="ANY" prefix="_" style="LOWERCASE" suffix="" />
      <rule entity="LOCAL_VARIABLE" visibility="ANY" specifier="ANY" prefix="_" style="LOWERCASE" suffix="" />
    </rules>
  </Objective-C-extensions>
<codeStyleSettings language="ObjectiveC">
    <option name="KEEP_BLANK_LINES_IN_DECLARATIONS" value="0" />
    <option name="KEEP_BLANK_LINES_IN_CODE" value="0" />
    <option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="1" />
    <option name="BLANK_LINES_AROUND_FIELD" value="1" />
    <option name="BLANK_LINES_AROUND_FIELD_IN_INTERFACE" value="1" />
    <option name="BRACE_STYLE" value="2" />
    <option name="CLASS_BRACE_STYLE" value="2" />
    <option name="ELSE_ON_NEW_LINE" value="true" />
    <option name="WHILE_ON_NEW_LINE" value="true" />
    <option name="CATCH_ON_NEW_LINE" value="true" />
    <option name="METHOD_CALL_CHAIN_WRAP" value="1" />
    <option name="BINARY_OPERATION_WRAP" value="2" />
    <option name="ARRAY_INITIALIZER_LBRACE_ON_NEXT_LINE" value="true" />
    <option name="ARRAY_INITIALIZER_RBRACE_ON_NEXT_LINE" value="true" />
    <option name="PLACE_ASSIGNMENT_SIGN_ON_NEXT_LINE" value="true" />
    <option name="IF_BRACE_FORCE" value="3" />
    <option name="DOWHILE_BRACE_FORCE" value="3" />
    <option name="WHILE_BRACE_FORCE" value="3" />
    <option name="FOR_BRACE_FORCE" value="3" />
    <option name="ENUM_CONSTANTS_WRAP" value="2" />
    <indentOptions>
      <option name="USE_TAB_CHARACTER" value="true" />
      <option name="SMART_TABS" value="true" />
      <option name="LABEL_INDENT_SIZE" value="4" />
      <option name="KEEP_INDENTS_ON_EMPTY_LINES" value="true" />
    </indentOptions>
  </codeStyleSettings>
```
