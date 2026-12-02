###### roe
![](assets/roe.png)


---
## 🛡️ Rules of Engagement

#### Software Engineering Standards, Coding Conventions, and AI-Assisted Development Guidelines


[Overview](#-overview) •
[Standards](#-development-standards) •
[Architecture](#-architectural-principles) •
[AI Development](#-ai-assisted-development) •
[Getting Started](#-getting-started) •
[Author](#-author)



 

## 📖 Overview

**Rules of Engagement (ROE)** is a centralized repository of software engineering standards, language-specific coding conventions, architectural requirements, documentation practices, and implementation guidelines intended to promote consistent, reliable, maintainable, and extensible software development.

The repository establishes a common engineering baseline for traditional software development and AI-assisted programming across multiple languages, frameworks, application architectures, and external service integrations.

Rather than relying exclusively on generic formatting recommendations, the standards emphasize explicit architectural decisions, predictable operational behavior, comprehensive documentation, functional preservation, and disciplined source-code modification.

The guidelines are particularly applicable to:

- Object-oriented application development.
- Enterprise software engineering.
- Artificial intelligence and machine learning applications.
- Agentic application development.
- Large language model integrations.
- External API wrappers and provider abstractions.
- Data science and analytical applications.
- Database connectivity and data-access frameworks.
- Desktop and web application development.
- Cloud-based application services.
- Reusable class libraries and software development kits.
- AI-generated source-code review and remediation.

> Software engineering quality is measured not merely by whether code executes, but by whether its architecture, behavior, contracts, documentation, and maintainability remain predictable throughout its operational lifecycle.

---

## 🎯 Mission

The mission of this repository is to establish a consistent software engineering framework that governs how source code is generated, reviewed, documented, maintained, extended, and repaired.

Its primary objectives are to:

- Preserve established application architecture.
- Establish predictable coding and formatting conventions.
- Promote explicit object-oriented design.
- Maintain consistent naming and type declarations.
- Centralize argument validation.
- Standardize exception handling.
- Establish comprehensive documentation requirements.
- Protect existing functionality during code modification.
- Reduce unnecessary abstraction and implementation complexity.
- Promote secure provider and credential management.
- Improve interoperability across application components.
- Establish repeatable source-code review procedures.
- Provide explicit instructions for AI-assisted software engineering.

---

## 📚 Development Standards

The repository contains language-specific development standards that translate shared engineering principles into concrete implementation requirements.

| Language | Documentation | Description |
| :--- | :--- | :--- |
| 🐍 Python | [Python Conventions](python-develooper/python-conventions.md) | Python formatting, object-oriented architecture, type annotations, Google-style docstrings, argument validation, provider integration, and structured exception handling. |
| 🔷 C# | [C-Sharp Conventions](csharp-developer/c-sharp-conventions.md) | C# formatting, strong typing, inheritance, interface implementation, XML documentation, encapsulation, database integration, asynchronous programming, and resource management. |

Each language-specific document provides applicable coding requirements, implementation examples, architectural conventions, and documentation patterns.

---

## 📁 Repository Structure

```text
rules-of-engagement/
│
├── assets/
│   └── roe.png
│
├── csharp-developer/
│   └── c-sharp-conventions.md
│
├── python-develooper/
│   └── python-conventions.md
│
├── .gitignore
└── README.md
```

| Directory or File | Responsibility |
| :--- | :--- |
| `assets/` | Repository graphics and supporting visual resources. |
| `csharp-developer/` | C# software engineering standards and coding conventions. |
| `python-develooper/` | Python software engineering standards and coding conventions. |
| `.gitignore` | Repository-specific source-control exclusions. |
| `README.md` | Repository overview, engineering philosophy, and documentation index. |

---

## 🏛️ Engineering Philosophy

The Rules of Engagement are founded on the principle that software development should favor explicitness, predictability, maintainability, and architectural consistency over unnecessary abstraction or stylistic novelty.

| Principle | Description |
| :--- | :--- |
| 🎯 Explicitness | Declare operational responsibilities, arguments, types, dependencies, and return contracts explicitly. |
| 🏗️ Architectural Integrity | Preserve established application structure, inheritance relationships, interfaces, and component responsibilities. |
| 🔒 Functional Preservation | Maintain existing functionality unless a demonstrated defect or explicit requirement necessitates a change. |
| 📐 Consistency | Apply uniform formatting, naming, documentation, and structural conventions throughout the codebase. |
| 🛡️ Defensive Programming | Validate external inputs and enforce relevant operational constraints at appropriate boundaries. |
| 📚 Documentation | Treat documentation as an integral component of the implementation rather than an optional supplement. |
| 🔄 Predictability | Maintain consistent method contracts, state transitions, exception behavior, and return values. |
| 🧹 Simplicity | Avoid unnecessary helpers, redundant conversions, excessive abstraction, and speculative restructuring. |
| 🔍 Inspectability | Maintain code that can be readily examined, understood, reviewed, and traced. |
| 🧪 Verifiability | Ground implementation decisions in source evidence, authoritative documentation, and appropriate testing. |
| 🔐 Security | Protect credentials, validate external data, and maintain appropriate execution safeguards. |
| ♻️ Maintainability | Favor durable implementations that support long-term maintenance and extension. |

---

## 🏗️ Architectural Principles

The repository establishes common architectural requirements applicable across supported programming languages.

### 🧩 Object-Oriented Design

Software components should encapsulate related behavior and state within clearly defined classes.

- Define shared base classes for common configuration and behavior.
- Derive specialized implementations from appropriate base classes.
- Establish explicit application-facing contracts.
- Maintain separation of responsibilities.
- Encapsulate provider-specific implementation details.
- Preserve established inheritance relationships.
- Avoid unnecessary inheritance layers.
- Avoid introducing abstractions that do not provide measurable architectural value.

### 🔌 Provider Encapsulation

External APIs, databases, cloud services, SDKs, and model providers should be exposed through dedicated application-facing abstractions.

```mermaid
flowchart TD
    A[Consuming Application] --> B[Application Interface]
    B --> C[Provider Wrapper]
    D[Central Configuration] --> C
    C --> E[Request Construction]
    E --> F[External API or SDK]
    F --> G[Response Processing]
    G --> H[Application Result]
    H --> A
```

Provider wrappers should retain appropriate operational parameters, provider configuration, response state, and processed results without requiring the consuming application to interact directly with provider-specific implementation details.

### 🔄 Instance-State Management

Stateful application components should maintain explicitly declared and appropriately initialized instance members.

The preferred operational sequence is:

```mermaid
flowchart TD
    A[Receive Arguments] --> B[Validate Arguments]
    B --> C[Assign Instance Members]
    C --> D[Construct Request]
    D --> E[Execute Operation]
    E --> F[Capture Response]
    F --> G[Process Result]
    G --> H[Return Typed Result]
    E --> I[Handle Operational Failure]
    I --> J[Report or Propagate Exception]
```

- Validate mandatory arguments before operational execution.
- Assign validated arguments to corresponding instance members.
- Invoke wrapped functionality using retained instance configuration.
- Preserve valid typed values without redundant conversion.
- Retain relevant operational results.
- Reset previous state when appropriate.
- Keep temporary processing variables local unless persistent state is required.
- Avoid unintended state mutation across operations.

### 🔑 Configuration Management

Application configuration should be centralized and separated from ordinary operational parameters.

- Obtain sensitive credentials from approved environment variables or secret-management systems.
- Expose configuration through the established application configuration infrastructure.
- Initialize provider configuration through constructors.
- Maintain consistent configuration hierarchies.
- Avoid hard-coded credentials.
- Avoid unnecessary credential parameters in public methods.
- Prevent sensitive configuration from appearing in logs or generated documentation.

---

## 🐍 Python Development

[![Python Standards](https://img.shields.io/badge/Read-Python_Conventions-3776AB?style=for-the-badge&logo=python&logoColor=white)](python-develooper/python-conventions.md)

The Python development standards establish a distinctive, explicitly typed, object-oriented programming style influenced by established enterprise software engineering practices.

### 📋 Principal Python Conventions

| Category | Standard |
| :--- | :--- |
| Class names | PascalCase |
| Method names | snake_case |
| Function names | snake_case |
| Instance members | snake_case |
| Parameters | snake_case |
| Configuration constants | UPPER_SNAKE_CASE |
| Indentation | Tabs |
| Formatting | Spaced parentheses, brackets, and braces |
| Type system | Explicit type annotations |
| Constructors | `__init__` |
| Base initialization | `super( ).__init__( )` |
| Properties | `@property` |
| Introspection | Explicit `__dir__` implementations where applicable |
| Documentation | Extended Google-style docstrings |
| Argument validation | `throw_if` |
| Exception handling | Structured `Error` and `Logger` infrastructure |
| Provider integration | Dedicated stateful wrapper classes |
| Configuration | Centralized configuration module |
| Documentation generation | MkDocs and mkdocstrings |

### 🛡️ Representative Python Pattern

```python
def fetch( self, query: str ) -> Result:
	"""Retrieve information from the configured provider.

	Purpose:
		Validates the supplied query, retains the operational
		argument, and executes the configured provider request.

	Args:
		query (str): Nonblank provider search expression.

	Returns:
		Result: The processed provider response.

	Raises:
		Error: Raised when validation or retrieval fails.
	"""
	try:
		throw_if( 'query', query )
		self.query = query
		self.result = self.provider.fetch( self.query )
		return self.result
	except Exception as e:
		exception = Error( e )
		exception.module = 'fetchers'
		exception.cause = 'Fetcher'
		exception.method = 'fetch( self, query: str ) -> Result'
		Logger( ).write( exception )
		raise exception
```

The example assumes the surrounding class and application infrastructure provide the referenced provider, result type, validation function, and exception classes.

### 📖 Python Standard Coverage

- Source-file organization.
- Formatting and whitespace.
- Naming conventions.
- Class architecture and organization.
- Explicit type annotations.
- Data-member declarations.
- Constructor initialization.
- Properties and introspection.
- Google-style documentation.
- Centralized argument validation.
- Structured exception handling.

---

## 🔷 C# Development

[![CSharp Standards](https://img.shields.io/badge/Read-C%23_Conventions-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](csharp-developer/c-sharp-conventions.md)

The C# development standards establish a strongly typed, object-oriented programming framework emphasizing explicit declarations, interface-based programming, controlled accessibility, deterministic resource management, and comprehensive XML documentation.

### 📋 Principal C# Conventions

| Category | Standard |
| :--- | :--- |
| Namespace names | PascalCase |
| Class names | PascalCase |
| Interface names | I-prefixed PascalCase |
| Method names | PascalCase |
| Property names | PascalCase |
| Parameters | camelCase |
| Backing fields | Underscore-prefixed camelCase |
| Local variables | Underscore-prefixed camelCase |
| Indentation | Four spaces |
| Scope delimiters | Allman braces |
| Formatting | Project-specific internal whitespace |
| Type system | Strong typing and explicit declarations |
| Constructors | Class-named constructors |
| Base initialization | `: base( )` |
| Constructor chaining | `: this( )` |
| Properties | Explicit accessors |
| Accessibility | Explicit access modifiers |
| Documentation | XML documentation comments |
| Argument validation | `ThrowIf` |
| Exception handling | Centralized `Fail( ex )` infrastructure |
| Asynchronous operations | Task-based contracts |
| Resource management | `IDisposable` and `using` |
| Data access | Typed ADO.NET abstractions |
| Documentation generation | XML documentation and DocFX-compatible tooling |

### 🛡️ Representative C# Pattern

```csharp
/// <summary>
/// Retrieves information from the configured provider.
/// </summary>
/// <param name="query">
/// The nonblank provider search expression.
/// </param>
/// <returns>
/// The processed provider result, or the documented
/// default value when retrieval fails.
/// </returns>
public Result Fetch( string query )
{
    try
    {
        ThrowIf.Empty( query, nameof( query ) );
        _query = query;
        _result = _provider.Fetch( _query );
        return _result;
    }
    catch( Exception ex )
    {
        Fail( ex );
        return default( Result );
    }
}
```

The example assumes the surrounding class and application infrastructure provide the referenced provider, result type, backing fields, guard method, and exception-reporting functionality.

### 📖 C# Standard Coverage

- Source-file organization.
- Formatting and whitespace.
- Naming conventions.
- Object-oriented class architecture.
- Interface implementation.
- Access modifiers and encapsulation.
- Strong typing and generics.
- XML documentation.
- Argument validation.
- Instance-state management.
- External API integration.
- Database and data-access conventions.
- Structured exception handling.
- Asynchronous programming.
- Deterministic resource management.
- Configuration and credential management.
- Static-analysis and inspection attributes.
- Source-code preservation.
- Implementation auditing.

---


## 🤖 AI-Assisted Development

The repository is intended to provide explicit engineering instructions to AI coding assistants, autonomous development agents, and large language model workflows.

AI-generated code should follow the same architectural, documentation, validation, and quality requirements applied to manually developed software.

### 🧠 AI Development Objectives

- Reduce architectural drift in generated source code.
- Improve consistency across independently generated modules.
- Preserve established coding preferences.
- Prevent speculative or unnecessary refactoring.
- Maintain predictable implementation contracts.
- Improve documentation completeness.
- Establish repeatable remediation procedures.
- Reduce functional regressions introduced by generated changes.
- Improve collaboration between human developers and AI development agents.


---

## 🚀 Getting Started

This repository primarily contains development documentation and engineering reference materials. No application runtime, package installation, or compilation is required to use the coding standards.



## 📐 Standards 

The coding conventions are intended to complement automated development and quality-assurance tools.

| Quality Control | Python Tools | C# Tools |
| :--- | :--- | :--- |
| Syntax validation | Python compiler | C# compiler |
| Static analysis | Pyright, mypy, Pylint | Roslyn analyzers, ReSharper |
| Security analysis | Bandit | .NET security analyzers |
| Unit testing | pytest, unittest | xUnit, NUnit, MSTest |
| Documentation | MkDocs, mkdocstrings | XML documentation, DocFX |
| Dependency management | pip, pyproject.toml | NuGet |
| IDE support | PyCharm, VS Code | Visual Studio, Rider |
| Source control | Git | Git |
| Continuous integration | GitHub Actions | GitHub Actions |

These tools are suggested enforcement mechanisms rather than prerequisites or claims of configured repository integrations.

Automated formatting and inspection tools should be configured to respect the established project-specific conventions rather than automatically replacing intentional architectural or formatting decisions.

---

## 🗺️ Roadmap

Potential extensions to the repository include additional language standards, automated compliance mechanisms, and specialized development guidance.

| Area | Potential Extension |
| :--- | :--- |
| 🐍 Python | Additional provider-wrapper and agent-development examples |
| 🔷 C# | Additional desktop, web, and enterprise architecture standards |
| 🟨 JavaScript | JavaScript development conventions |
| 🔵 TypeScript | Strongly typed frontend and backend conventions |
| 🗃️ SQL | Database development and query conventions |
| ⚙️ C++ | Native application and resource-management conventions |
| 📊 VBA | Office automation and analytical development conventions |
| 🤖 AI Agents | Agent architecture and tool-calling standards |
| 🧠 Machine Learning | Model development, evaluation, and deployment standards |
| 🔐 Security | Secure development and credential-management requirements |
| 🧪 Testing | Unit, integration, and regression testing conventions |
| 🔍 Compliance | Automated source-code convention validation |
| 📚 Documentation | Centralized documentation portal |
| 🔄 CI/CD | Automated engineering quality gates |
| 📐 IDE Configuration | Shared formatting and inspection configuration |



---

## 🔗 References

The following resources provide supplementary language, framework, and software engineering documentation.

| Resource | Description |
| :--- | :--- |
| [Python Documentation](https://docs.python.org/) | Official Python language and standard-library documentation. |
| [Python Typing](https://docs.python.org/3/library/typing.html) | Python type-annotation documentation. |
| [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) | Supplementary Python documentation and style reference. |
| [Microsoft C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/) | Official C# language documentation. |
| [.NET Documentation](https://learn.microsoft.com/en-us/dotnet/) | Official .NET framework and platform documentation. |
| [C# XML Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/) | C# XML documentation reference. |
| [ADO.NET Documentation](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/) | Database connectivity and data-access documentation. |
| [MkDocs](https://www.mkdocs.org/) | Markdown-based documentation generation. |
| [mkdocstrings](https://mkdocstrings.github.io/) | Automated source-code documentation for MkDocs. |
| [DocFX](https://dotnet.github.io/docfx/) | .NET API and technical documentation generation. |
| [GitHub Documentation](https://docs.github.com/) | Source-control and repository-management documentation. |
| [Mermaid](https://mermaid.js.org/) | Markdown-compatible diagram generation. |

External references supplement the repository's established conventions and do not automatically supersede intentional project-specific architectural or formatting requirements.

---

## 👨‍💻 Author

**Terry D. Eppler**

Software Engineering · Artificial Intelligence · Data Science · Financial Systems · Application Architecture

| Resource | Link |
| :--- | :--- |
| GitHub | [is-leeroy-jenkins](https://github.com/is-leeroy-jenkins) |
| Repository | [Rules of Engagement](https://github.com/is-leeroy-jenkins/rules-of-engagement) |

---

## 🏁 Summary

The Rules of Engagement repository establishes a common software engineering styles for consistent, disciplined, and maintainable development across programming languages, application architectures, provider integrations, and AI-assisted development environments.
 

| Objective | Engineering Standard |
| :--- | :--- |
| 🏛️ Architecture | Explicit, predictable object-oriented design |
| 🔒 Preservation | Protection of existing functionality and contracts |
| 🎨 Consistency | Established language-specific coding conventions |
| 🔤 Type Safety | Explicit and meaningful type declarations |
| 🛡️ Validation | Centralized guard-clause infrastructure |
| 🔄 State Management | Predictable instance initialization and mutation |
| 📚 Documentation | Comprehensive and accurate technical documentation |
| 🚨 Error Handling | Structured operational exception management |
| 🔐 Security | Controlled configuration and credential management |
| ♻️ Maintainability | Minimal necessary changes and durable implementations |
| 🤖 AI Development | Explicit engineering guidance for AI-generated code |
| ✅ Verification | Evidence-based implementation review and quality assurance |

---

<div align="left">

### 🛡️ Rules of Engagement

**Engineering Discipline by Design.**

*Preserve the architecture. Maintain the contract. Document the implementation. Verify the result.*

---

[![GitHub](https://img.shields.io/badge/GitHub-is--leeroy--jenkins-181717?style=for-the-badge&logo=github)](https://github.com/is-leeroy-jenkins)
![Python](https://img.shields.io/badge/Python-Coding_Standards-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CSharp](https://img.shields.io/badge/C%23-Coding_Standards-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Object_Oriented-34495E?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Documentation-Engineering_Standards-007ACC?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Assisted_Development-412991?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Rules_of_Engagement-181717?style=for-the-badge&logo=github)

**Developed and maintained by Terry D. Eppler**

</div>
