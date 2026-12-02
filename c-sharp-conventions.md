
## 📖 Overview

This document establishes C# coding standards and conventions for object-oriented application development, framework integration, external API integration, database connectivity, provider encapsulation, argument validation, documentation, resource management, and structured exception handling.

The standards emphasize:

- Explicit object-oriented architecture.
- Consistent source-code formatting.
- Strong typing and explicit member declarations.
- Predictable instance-state management.
- Encapsulation through controlled access modifiers.
- Interface-based programming.
- Centralized argument validation.
- Structured exception handling.
- Deterministic resource management.
- Maintainable provider and application interfaces.
- Appropriate synchronous and asynchronous execution.
- Comprehensive XML documentation compatible with automated documentation generation.
- Preservation of established application architecture and public interfaces.

These conventions are based on the established C# development patterns demonstrated in `BudgetAdapter.cs` and adapted from the corresponding Python coding standards.

 

## 🏛️ Class Definition Example

> The following example demonstrates the preferred C# class architecture, namespace organization, inheritance model, interface implementation, property declarations, constructor chaining, provider dispatch, and exception-handling conventions.

The example is an abbreviated representation of the `BudgetAdapter` implementation. Base classes, interfaces, enumerations, backing fields, provider factory methods, and other existing dependencies are assumed to be available within the application.

```csharp
namespace Badger
{
    using System;
    using System.Data;
    using System.Data.Common;
    using System.Diagnostics.CodeAnalysis;
    using System.Threading.Tasks;

    /// <summary>
    /// Provides a provider-independent interface for creating
    /// budget data adapters.
    /// </summary>
    /// <remarks>
    /// Coordinates database provider selection, SQL statement
    /// configuration, connection management, and data adapter
    /// creation through the underlying adapter infrastructure.
    /// </remarks>
    /// <seealso cref="T:Badger.AdapterBase" />
    /// <seealso cref="T:Badger.IBudgetAdapter" />
    [ SuppressMessage( "ReSharper", "MemberCanBePrivate.Global" ) ]
    [ SuppressMessage( "ReSharper", "MemberCanBeInternal" ) ]
    [ SuppressMessage( "ReSharper", "ClassCanBeSealed.Global" ) ]
    [ SuppressMessage( "ReSharper", "ConvertSwitchStatementToSwitchExpression" ) ]
    [ SuppressMessage( "ReSharper", "RedundantBaseConstructorCall" ) ]
    public class BudgetAdapter : AdapterBase, IBudgetAdapter
    {
        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the budget data source.
        /// </summary>
        /// <value>
        /// The source associated with the current adapter.
        /// </value>
        public Source Source
        {
            get
            {
                return _source;
            }
            private protected set
            {
                _source = value;
            }
        }

        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the database provider.
        /// </summary>
        /// <value>
        /// The provider responsible for database connectivity
        /// and command execution.
        /// </value>
        public Provider Provider
        {
            get
            {
                return _provider;
            }
            private protected set
            {
                _provider = value;
            }
        }

        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the type of database command.
        /// </summary>
        /// <value>
        /// The command enumeration associated with the adapter.
        /// </value>
        public Command CommandType
        {
            get
            {
                return _commandType;
            }
            private protected set
            {
                _commandType = value;
            }
        }

        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the database connection.
        /// </summary>
        /// <value>
        /// The provider-specific database connection.
        /// </value>
        public DbConnection DataConnection
        {
            get
            {
                return _dataConnection;
            }
            private protected set
            {
                _dataConnection = value;
            }
        }

        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the SQL statement.
        /// </summary>
        /// <value>
        /// The SQL statement associated with the current
        /// database operation.
        /// </value>
        public ISqlStatement SqlStatement
        {
            get
            {
                return _sqlStatement;
            }
            private protected set
            {
                _sqlStatement = value;
            }
        }

        /// <inheritdoc />
        /// <summary>
        /// Gets or sets the command text.
        /// </summary>
        /// <value>
        /// The SQL command text submitted to the provider.
        /// </value>
        public string CommandText
        {
            get
            {
                return _commandText;
            }
            private protected set
            {
                _commandText = value;
            }
        }

        /// <summary>
        /// Initializes a new instance of the
        /// <see cref="T:Badger.BudgetAdapter" /> class.
        /// </summary>
        /// <remarks>
        /// Initializes the default schema, mapping, update,
        /// and provider-specific adapter configuration.
        /// </remarks>
        public BudgetAdapter( )
            : base( )
        {
            MissingSchemaAction = MissingSchemaAction.AddWithKey;
            MissingMappingAction = MissingMappingAction.Passthrough;
            ContinueUpdateOnError = true;
            AcceptChangesDuringFill = true;
            AcceptChangesDuringUpdate = true;
            ReturnProviderSpecificTypes = true;
        }

        /// <summary>
        /// Initializes a new instance of the
        /// <see cref="T:Badger.BudgetAdapter" /> class.
        /// </summary>
        /// <param name="source">
        /// The budget data source.
        /// </param>
        /// <param name="provider">
        /// The database provider.
        /// </param>
        /// <param name="commandType">
        /// The database command type. Defaults to
        /// <see cref="Command.SELECTALL" />.
        /// </param>
        public BudgetAdapter( Source source, Provider provider,
            Command commandType = Command.SELECTALL )
            : this( )
        {
            _source = source;
            _provider = provider;
            _commandType = commandType;
            _sqlStatement = new SqlStatement( _source, _provider,
                _commandType );

            _dataConnection = new BudgetConnection( _source, _provider )
                ?.Create( );

            _commandText = _sqlStatement.CommandText;
        }

        /// <summary>
        /// Initializes a new instance of the
        /// <see cref="T:Badger.BudgetAdapter" /> class.
        /// </summary>
        /// <param name="sqlStatement">
        /// The configured SQL statement.
        /// </param>
        public BudgetAdapter( ISqlStatement sqlStatement )
            : this( )
        {
            _sqlStatement = sqlStatement;
            _source = _sqlStatement.Source;
            _provider = _sqlStatement.Provider;
            _commandText = _sqlStatement.CommandText;
            _dataConnection = new BudgetConnection( _source, _provider )
                ?.Create( );
        }

        /// <inheritdoc />
        /// <summary>
        /// Creates a data adapter for the configured
        /// database provider.
        /// </summary>
        /// <returns>
        /// A provider-specific <see cref="DbDataAdapter" />
        /// instance, or null when adapter creation fails.
        /// </returns>
        public DbDataAdapter Create( )
        {
            try
            {
                switch( _provider )
                {
                    case Provider.SQLite:
                    {
                        return CreateSQLiteAdapter( );
                    }
                    case Provider.SqlCe:
                    {
                        return CreateSqlCompactAdapter( );
                    }
                    case Provider.SqlServer:
                    {
                        return CreateSqlDataAdapter( );
                    }
                    case Provider.Excel:
                    case Provider.CSV:
                    case Provider.Access:
                    case Provider.OleDb:
                    {
                        return CreateOleDbAdapter( );
                    }
                    default:
                    {
                        return CreateOleDbAdapter( );
                    }
                }
            }
            catch( Exception ex )
            {
                Fail( ex );
                return default( DbDataAdapter );
            }
        }
    }
}
```

---

## 📁 Source-File Organization

> Source files shall maintain a consistent organizational structure that clearly identifies assembly responsibilities, licensing information, dependencies, namespaces, class relationships, and implemented functionality.

- Begin each source file with a comprehensive file header.
- Include the assembly name, filename, author, creation date, and modification information.
- Include copyright, licensing, and author contact information.
- Include a source-file summary describing its responsibilities.
- Preserve existing copyright and licensing information.
- Use block-scoped namespace declarations.
- Place `using` directives inside the namespace declaration.
- Group framework dependencies before application-specific dependencies.
- Avoid unnecessary or unused namespace imports.
- Use namespaces to organize related application functionality.
- Define shared base classes and interfaces in their appropriate source files.
- Group related provider functionality within dedicated classes.
- Prefer one principal public class, interface, enumeration, or structure per source file.
- Name source files according to their principal declared type.
- Centralize exception reporting and shared validation functionality within the application infrastructure.
- Preserve existing assembly boundaries and namespace organization.
- Avoid introducing unnecessary dependencies between unrelated application components.

### 📑 Preferred Source-File Structure

| Order | Section |
| :---: | :--- |
| 1 | Source-file header and assembly information |
| 2 | Copyright and licensing information |
| 3 | Source-file summary |
| 4 | Namespace declaration |
| 5 | Framework `using` directives |
| 6 | Application-specific `using` directives |
| 7 | Class or interface XML documentation |
| 8 | Attributes and inspection suppressions |
| 9 | Class or interface declaration |
| 10 | Member declarations and implementation |

### 📄 Source-File Header Template

```csharp
// ******************************************************************************************
//     Assembly:                AssemblyName
//     Filename:                ClassName.cs
//     Author:                  AuthorName
//     Created:                 MM-DD-YYYY
//
//     Last Modified By:        AuthorName
//     Last Modified On:        MM-DD-YYYY
// ******************************************************************************************
// <copyright file="ClassName.cs" company="CompanyName">
//     Application description.
//
//     Copyright © YYYY AuthorName
//
//     Applicable licensing information.
//
//     Author contact information.
// </copyright>
// <summary>
//     Describes the responsibilities of the source file.
// </summary>
// ******************************************************************************************

namespace AssemblyName
{
    using System;
    using System.Collections.Generic;
    using System.Diagnostics.CodeAnalysis;
}
```

---

## 🎨 Formatting and Whitespace

> Source code shall follow the established project-specific formatting conventions to maintain visual consistency, readability, and structural clarity.

The project uses a customized C# formatting style characterized by Allman braces, explicit whitespace within method-call parentheses, expanded property accessors, and clearly delineated control-flow blocks.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Use four spaces for each indentation level. | Four spaces per scope |
| 2 | Use Allman-style braces. | Opening braces on separate lines |
| 3 | Place closing braces on separate lines. | Aligned with the owning declaration |
| 4 | Insert whitespace inside method-call parentheses. | `Create( provider )` |
| 5 | Insert whitespace inside method-declaration parentheses. | `Create( Provider provider )` |
| 6 | Insert whitespace inside empty parentheses. | `Create( )` |
| 7 | Omit whitespace between method names and opening parentheses. | `Create( )` |
| 8 | Omit whitespace between control-flow keywords and opening parentheses. | `if( condition )` |
| 9 | Insert whitespace inside control-flow parentheses. | `switch( _provider )` |
| 10 | Insert whitespace inside exception-handler parentheses. | `catch( Exception ex )` |
| 11 | Insert whitespace inside array brackets. | `string[ ]` |
| 12 | Insert whitespace inside indexer brackets. | `_commands[ key ]` |
| 13 | Do not insert whitespace inside generic type brackets. | `List<string>` |
| 14 | Include whitespace after generic argument separators. | `Dictionary<string, object>` |
| 15 | Insert whitespace inside attribute brackets. | `[ SuppressMessage( ... ) ]` |
| 16 | Include spaces around assignment operators. | `_provider = provider;` |
| 17 | Include spaces around arithmetic and comparison operators. | `_count > 0` |
| 18 | Include spaces around inheritance declaration colons. | `BudgetAdapter : AdapterBase` |
| 19 | Include spaces around optional parameter assignments. | `int count = 10` |
| 20 | Place constructor initializers on continuation lines. | `: base( )` |
| 21 | Use double quotes for string literals. | `"Badger"` |
| 22 | Use single quotes for character literals. | `'A'` |
| 23 | Terminate executable statements with semicolons. | `return _provider;` |
| 24 | Use blank lines to separate logical processing blocks. | Initialization, processing, return |
| 25 | Use blank lines between member declarations. | Properties, constructors, methods |
| 26 | Wrap lengthy parameter lists across continuation lines. | Multi-parameter constructors |
| 27 | Indent continuation lines relative to their owning statement. | Wrapped method invocations |
| 28 | Use explicit braces for control-flow blocks. | `if`, `else`, `for`, `while` |
| 29 | Use explicit blocks for executable `switch` cases. | `case Provider.SQLite:` |
| 30 | Prefer expanded property accessors for explicitly backed properties. | Separate `get` and `set` blocks |
| 31 | Prefer block-bodied methods over expression-bodied alternatives. | Explicit method body |
| 32 | Preserve whitespace within multiline LINQ expressions. | One operation per continuation line |
| 33 | Remove unnecessary trailing whitespace. | No whitespace-only line endings |

### 📐 Class Declaration Formatting

```csharp
public class BudgetAdapter : AdapterBase, IBudgetAdapter
{
}
```

### 🔧 Method Declaration Formatting

```csharp
public DbDataAdapter Create( Provider provider )
{
    _provider = provider;
    return Create( );
}
```

### 🔀 Conditional Statement Formatting

```csharp
if( !string.IsNullOrEmpty( _commandText ) )
{
    return _commandText;
}
else
{
    return string.Empty;
}
```

### 🔁 Switch Statement Formatting

```csharp
switch( _provider )
{
    case Provider.SQLite:
    {
        return CreateSQLiteAdapter( );
    }
    case Provider.SqlServer:
    {
        return CreateSqlDataAdapter( );
    }
    case Provider.Excel:
    case Provider.CSV:
    case Provider.Access:
    case Provider.OleDb:
    {
        return CreateOleDbAdapter( );
    }
    default:
    {
        return default( DbDataAdapter );
    }
}
```

### 🔗 Constructor Formatting

```csharp
public BudgetAdapter( Source source, Provider provider,
    Command commandType = Command.SELECTALL )
    : this( )
{
    _source = source;
    _provider = provider;
    _commandType = commandType;
}
```

### 📦 Collection Formatting

```csharp
var _providers = new List<Provider>
{
    Provider.SQLite,
    Provider.SqlServer,
    Provider.OleDb
};

var _commands = new Dictionary<string, DbCommand>
{
    { "SELECT", _selectCommand },
    { "UPDATE", _updateCommand }
};
```

---

## 🏷️ Naming Conventions

> Identifiers shall use descriptive and consistent naming conventions that communicate their purpose, scope, visibility, and operational responsibilities.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Use PascalCase for namespace names. | `Badger` |
| 2 | Use PascalCase for class names. | `BudgetAdapter` |
| 3 | Use PascalCase for structure names. | `BudgetRecord` |
| 4 | Prefix interface names with uppercase `I`. | `IBudgetAdapter` |
| 5 | Use PascalCase for enumeration type names. | `Provider` |
| 6 | Use PascalCase for new enumeration members. | `Provider.SqlServer` |
| 7 | Preserve established enumeration members and acronyms. | `Command.SELECTALL` |
| 8 | Use PascalCase for method names. | `CreateSQLiteAdapter` |
| 9 | Use PascalCase for property names. | `DataConnection` |
| 10 | Use PascalCase for event names. | `ConnectionChanged` |
| 11 | Use PascalCase for delegate names. | `CommandHandler` |
| 12 | Use camelCase for method parameters. | `commandType` |
| 13 | Use camelCase for constructor parameters. | `sqlStatement` |
| 14 | Prefix nonpublic backing fields with an underscore. | `_provider` |
| 15 | Prefix local variables with an underscore. | `_adapter` |
| 16 | Use camelCase following the underscore prefix. | `_commandText` |
| 17 | Use PascalCase for newly declared constants. | `DefaultTimeout` |
| 18 | Use descriptive names for Boolean properties. | `ContinueUpdateOnError` |
| 19 | Use descriptive names for Boolean methods. | `IsSupported( )` |
| 20 | Use verb-based names for operational methods. | `Create`, `Execute`, `Update` |
| 21 | Use noun-based names for properties and stored data. | `Commands`, `Provider` |
| 22 | Use the `Async` suffix for asynchronous operations. | `CreateAsync( )` |
| 23 | Use the `Options` suffix for supported-value properties. | `ProviderOptions` |
| 24 | Use descriptive plural names for collections. | `_commands`, `_providers` |
| 25 | Use established abbreviations for framework types and providers. | `DbConnection`, `SQLite`, `SQL` |
| 26 | Use `ex` for caught exception variables. | `catch( Exception ex )` |
| 27 | Avoid leading underscores in ordinary method names. | `CreateAdapter( )` |
| 28 | Avoid ambiguous or excessively abbreviated identifiers. | `_commandText` rather than `_ct` |
| 29 | Preserve established public identifiers unless a change is required. | Existing interface contracts |
| 30 | Use `T` or descriptive `T`-prefixed names for generic type parameters. | `T`, `TResult`, `TSource` |

### 📋 Identifier Categories

| Identifier Category | Naming Pattern | Example |
| :--- | :--- | :--- |
| Namespace | PascalCase | `Badger` |
| Class | PascalCase | `BudgetAdapter` |
| Interface | I + PascalCase | `IBudgetAdapter` |
| Enumeration | PascalCase | `Provider` |
| Method | PascalCase | `CreateAdapter` |
| Property | PascalCase | `CommandText` |
| Event | PascalCase | `DataChanged` |
| Constant | PascalCase | `DefaultTimeout` |
| Backing field | Underscore + camelCase | `_commandText` |
| Local variable | Underscore + camelCase | `_adapter` |
| Parameter | camelCase | `commandType` |
| Exception variable | `ex` | `Exception ex` |
| Generic parameter | T + descriptive name | `TResult` |
| Asynchronous method | PascalCase + Async | `CreateAsync` |

---

## 🏗️ Class Architecture and Organization

> Classes shall employ object-oriented design principles that promote encapsulation, inheritance, interface-based programming, predictable state management, and separation of responsibilities.

### 🧩 Architectural Conventions

- Favor object-oriented encapsulation over collections of unrelated static methods.
- Define shared base classes for common configuration and behavior.
- Derive specialized classes from appropriate base classes.
- Define interfaces that establish public application contracts.
- Implement interfaces explicitly where required by the architecture.
- Encapsulate external providers within dedicated classes.
- Encapsulate database connectivity within connection and adapter abstractions.
- Encapsulate SQL construction within dedicated statement classes.
- Encapsulate command creation within command factories.
- Separate provider configuration from provider execution.
- Declare typed backing fields before properties and constructors when fields belong to the current class.
- Reuse inherited backing fields instead of redeclaring equivalent members.
- Expose appropriate instance state through public properties.
- Restrict state mutation through appropriate access modifiers.
- Initialize instance state through constructors.
- Use constructor overloading for distinct initialization workflows.
- Use constructor chaining to consolidate shared initialization.
- Invoke base constructors using `base( )` where appropriate.
- Invoke another constructor using `this( )` where appropriate.
- Keep constructors primarily responsible for configuration and initialization.
- Defer expensive external operations until needed where the existing architecture permits.
- Keep property accessors simple and free of unnecessary processing.
- Define common operational interfaces in base classes or interfaces.
- Use abstract members when derived classes must implement required functionality.
- Use virtual members when derived classes may specialize existing functionality.
- Use `override` when implementing inherited virtual or abstract members.
- Use `NotImplementedException` only for deliberately unimplemented operations.
- Maintain provider-specific behavior within the appropriate derived class or factory.
- Preserve established inheritance relationships and public interfaces.
- Avoid unnecessary abstractions, helper classes, and inheritance layers.

### 📐 Preferred Class-Member Ordering

| Order | Member Category | Purpose |
| :---: | :--- | :--- |
| 1 | Class XML documentation | Documents class responsibilities and relationships. |
| 2 | Class attributes | Declares metadata and inspection suppressions. |
| 3 | Class declaration | Defines inheritance and interface implementation. |
| 4 | Constants | Defines fixed class-level values. |
| 5 | Static fields | Defines state shared across instances. |
| 6 | Instance backing fields | Defines instance-specific state. |
| 7 | Events | Exposes application notifications. |
| 8 | Properties | Exposes controlled access to instance state. |
| 9 | Default constructor | Initializes shared configuration. |
| 10 | Overloaded constructors | Supports specialized initialization workflows. |
| 11 | Public operational methods | Implements the public application contract. |
| 12 | Protected operational methods | Implements functionality available to derived classes. |
| 13 | Nonpublic helper methods | Implements internal processing functionality. |
| 14 | Resource cleanup methods | Implements disposal and resource release. |

Only include member categories required by the class.

### 🔗 Inheritance and Interface Implementation

```csharp
public class BudgetAdapter : AdapterBase, IBudgetAdapter
{
}
```

- Declare the base class before implemented interfaces.
- Separate implemented interfaces using commas.
- Use interfaces to express capabilities and application contracts.
- Use inheritance to share established behavior and state.
- Avoid using inheritance solely to reuse unrelated methods.

### 🏭 Provider Abstraction

The established adapter architecture separates database functionality into specialized responsibilities.

| Component | Responsibility |
| :--- | :--- |
| `AdapterBase` | Shared adapter behavior and state |
| `IBudgetAdapter` | Public adapter contract |
| `BudgetAdapter` | Provider-independent adapter implementation |
| `BudgetConnection` | Database connection construction |
| `ISqlStatement` | SQL statement contract |
| `SqlStatement` | SQL statement construction |
| `IBudgetCommand` | Database command contract |
| `DbConnection` | Provider-independent connection abstraction |
| `DbCommand` | Provider-independent command abstraction |
| `DbDataAdapter` | Provider-independent adapter abstraction |

### ⚙️ Constructor Chaining

```csharp
public BudgetAdapter( )
    : base( )
{
    MissingSchemaAction = MissingSchemaAction.AddWithKey;
    MissingMappingAction = MissingMappingAction.Passthrough;
    ContinueUpdateOnError = true;
    AcceptChangesDuringFill = true;
    AcceptChangesDuringUpdate = true;
    ReturnProviderSpecificTypes = true;
}

public BudgetAdapter( Source source, Provider provider )
    : this( )
{
    _source = source;
    _provider = provider;
}
```

> Shared initialization belongs in the default constructor or an appropriate common constructor rather than being duplicated throughout overloaded constructors.

 

## 🔐 Access Modifiers and Encapsulation

> Access modifiers shall be explicitly selected to establish predictable visibility, controlled state mutation, and appropriate inheritance boundaries.

| Access Modifier | Intended Usage |
| :--- | :--- |
| `public` | Members exposed through the application-facing interface |
| `private` | Members restricted to the declaring type |
| `protected` | Members available to the declaring type and derived types |
| `internal` | Members restricted to the current assembly |
| `protected internal` | Members accessible within the assembly or from derived types |
| `private protected` | Members accessible within the declaring type and derived types in the same assembly |

### 🛡️ Encapsulation Requirements

- Explicitly declare access modifiers for classes and members.
- Use `public` for established application-facing contracts.
- Use `private` for implementation details that do not require inheritance access.
- Use `protected` for members intended for derived classes across assembly boundaries.
- Use `private protected` for implementation members shared with derived classes within the same assembly.
- Use `internal` for assembly-level implementation types and members.
- Avoid exposing mutable backing fields publicly.
- Expose instance state through appropriately scoped properties.
- Restrict property setters when external consumers should not modify the underlying state.
- Do not broaden member visibility solely to simplify implementation.
- Preserve established accessibility requirements when modifying existing classes.

### 🔒 Controlled Property Mutation

```csharp
public Provider Provider
{
    get
    {
        return _provider;
    }
    private protected set
    {
        _provider = value;
    }
}
```

> The getter exposes the provider to application consumers, while the restricted setter limits mutation to the declaring class and derived classes within the same assembly.

---

## 🔤 Type Declarations and Strong Typing

> Explicit type declarations shall establish predictable member contracts, improve static analysis, and communicate supported input and output types.

| No. | Convention | Example |
| :---: | :--- | :--- |
| 1 | Declare explicit types for all method parameters. | `Provider provider` |
| 2 | Declare explicit return types for all methods. | `DbDataAdapter Create( )` |
| 3 | Use `void` for methods that do not return a value. | `void Reset( )` |
| 4 | Do not specify return types for constructors. | `BudgetAdapter( )` |
| 5 | Declare explicit types for backing fields. | `DbConnection _dataConnection` |
| 6 | Declare explicit types for properties. | `public string CommandText` |
| 7 | Use C# primitive type aliases where applicable. | `string`, `int`, `bool`, `double` |
| 8 | Use actual framework and SDK types where available. | `DbConnection` |
| 9 | Use interface types for abstract application contracts. | `ISqlStatement` |
| 10 | Use interface types for collection contracts where appropriate. | `IDictionary<string, object>` |
| 11 | Use concrete collection types when constructing collections. | `new Dictionary<string, object>( )` |
| 12 | Specify generic collection element types. | `List<string>` |
| 13 | Specify dictionary key and value types. | `Dictionary<string, DbCommand>` |
| 14 | Use nested generic types when required by the data structure. | `Dictionary<string, List<string>>` |
| 15 | Use nullable value types where absence has semantic meaning. | `int?` |
| 16 | Use nullable reference annotations where enabled and appropriate. | `DbConnection?` |
| 17 | Use `object` for genuinely heterogeneous values. | `IDictionary<string, object>` |
| 18 | Use `dynamic` only when runtime binding is necessary. | Interoperability scenarios |
| 19 | Use `var` for local variables where the inferred type is evident. | `var _adapter = new SqlDataAdapter( );` |
| 20 | Use explicit parameters instead of unnecessary variadic arguments. | `Create( Source source, Provider provider )` |
| 21 | Use meaningful optional parameter defaults. | `int count = 10` |
| 22 | Use `null` defaults only when omission has semantic meaning. | Optional reference argument |
| 23 | Use enumerations for finite sets of supported values. | `Provider`, `Command` |
| 24 | Use `decimal` for financial and monetary calculations. | `decimal _amount` |
| 25 | Use `Task<TResult>` for asynchronous operations returning values. | `Task<DbDataAdapter>` |
| 26 | Use `Task` for asynchronous operations without return values. | `Task ExecuteAsync( )` |
| 27 | Use explicit casts only when required. | `(DbCommand) value` |
| 28 | Avoid redundant conversions of already valid typed values. | Preserve `Provider` arguments |

### 📦 Preferred Collection Types

| Type | Intended Usage |
| :--- | :--- |
| `T[ ]` | Fixed-length, indexed collections |
| `List<T>` | Mutable, ordered collections |
| `IList<T>` | Indexed collection contracts |
| `IEnumerable<T>` | Sequential enumeration |
| `ICollection<T>` | General mutable collection contracts |
| `Dictionary<TKey, TValue>` | Key-value storage |
| `IDictionary<TKey, TValue>` | Key-value collection contracts |
| `HashSet<T>` | Unique values and membership testing |
| `IReadOnlyList<T>` | Read-only indexed collection contracts |
| `IReadOnlyDictionary<TKey, TValue>` | Read-only key-value contracts |

### 🧮 Financial Data Types

| Data Category | Preferred Type |
| :--- | :--- |
| Monetary amount | `decimal` |
| Appropriation balance | `decimal` |
| Obligation | `decimal` |
| Expenditure | `decimal` |
| Financial percentage | `decimal` |
| Statistical measurement | `double` |
| Record count | `int` or `long` |
| Database identifier | Provider-defined identifier type |
| Fiscal year | `int` or established fiscal-year type |
| Transaction date | `DateTime` |
| Offset-aware timestamp | `DateTimeOffset` |
| Boolean indicator | `bool` |

### 🔍 Local Variable Declaration

```csharp
var _adapter = CreateSQLiteAdapter( );
var _connection = new BudgetConnection( _source, _provider );
var _commands = new Dictionary<string, DbCommand>( );
```

> Use `var` where the variable type is evident from its initialization or surrounding context. Use explicit types when they improve readability or establish an important contract.

 

## 📚 Documentation Conventions

> All source-code documentation shall follow a consistent C# XML documentation format suitable for IntelliSense, compiler-generated XML documentation, DocFX, Sandcastle-compatible tooling, and other automated API documentation systems.

### 📝 General Documentation Requirements

- Document every class, interface, structure, enumeration, constructor, field, property, event, and method.
- Use triple-slash XML documentation comments.
- Begin documentation with a meaningful `<summary>` element.
- Describe the responsibilities of the documented member.
- Use `<remarks>` for additional operational details.
- Document every constructor and method parameter using `<param>`.
- Document method return values using `<returns>`.
- Document property values using `<value>`.
- Document relevant exceptions using `<exception>`.
- Document generic type parameters using `<typeparam>`.
- Use `<typeparamref>` when referencing generic parameters.
- Use `<paramref>` when referencing method parameters.
- Use `<see>` for inline references to related types and members.
- Use `<seealso>` for related classes, interfaces, or functionality.
- Use `<inheritdoc />` when documentation is inherited from a base member or interface.
- Use `<example>` for meaningful usage examples.
- Use `<code>` for multiline code examples within XML documentation.
- Use `<c>` for inline code identifiers.
- Use `<para>` to separate documentation paragraphs where necessary.
- Document parameter constraints and optional defaults.
- Document nullable return values and failure conditions accurately.
- Document method side effects and retained instance state.
- Document resource ownership and disposal requirements.
- Document asynchronous execution behavior accurately.
- Document provider-specific behavior and limitations.
- Ensure parameter documentation matches actual parameter names.
- Ensure documentation remains synchronized with method signatures.
- Avoid empty documentation elements.
- Avoid generated documentation that merely repeats member names.
- Use implementation comments to explain meaningful design decisions.
- Avoid conversational or unnecessary commentary in source-code comments.

### 📋 Documentation Sections

| XML Element | Purpose |
| :--- | :--- |
| `<summary>` | Describes the documented member and its responsibilities. |
| `<remarks>` | Explains operational behavior, design constraints, or additional context. |
| `<param>` | Documents method or constructor arguments. |
| `<returns>` | Documents method return values. |
| `<value>` | Documents the value exposed by a property. |
| `<exception>` | Documents exceptions and their triggering conditions. |
| `<typeparam>` | Documents generic type parameters. |
| `<typeparamref>` | References generic type parameters. |
| `<paramref>` | References method parameters. |
| `<see>` | Creates an inline reference to another type or member. |
| `<seealso>` | Identifies related classes or members. |
| `<inheritdoc />` | Inherits documentation from an existing contract. |
| `<example>` | Provides a representative usage example. |
| `<code>` | Provides a multiline code example. |
| `<c>` | Formats an inline code identifier. |
| `<para>` | Defines a separate documentation paragraph. |
| `<list>` | Defines a structured documentation list. |

### 🏛️ Class Documentation Template

```csharp
/// <summary>
/// Describes the principal responsibilities of the class.
/// </summary>
/// <remarks>
/// Explains the operational context, provider integration,
/// inherited functionality, and instance-state management
/// associated with the class.
/// </remarks>
/// <seealso cref="T:Namespace.BaseClass" />
/// <seealso cref="T:Namespace.IInterface" />
public class ClassName : BaseClass, IInterface
{
}
```

### 📦 Field Documentation Template

```csharp
/// <summary>
/// The database provider associated with the
/// current adapter instance.
/// </summary>
private protected Provider _provider;
```

### 🔑 Property Documentation Template

```csharp
/// <summary>
/// Gets or sets the database provider.
/// </summary>
/// <value>
/// The database provider associated with the
/// current adapter instance.
/// </value>
public Provider Provider
{
    get
    {
        return _provider;
    }
    private protected set
    {
        _provider = value;
    }
}
```

### 🏗️ Constructor Documentation Template

```csharp
/// <summary>
/// Initializes a new instance of the
/// <see cref="T:Badger.BudgetAdapter" /> class.
/// </summary>
/// <param name="source">
/// The budget data source.
/// </param>
/// <param name="provider">
/// The database provider.
/// </param>
/// <param name="commandType">
/// The command type associated with the adapter.
/// Defaults to <see cref="Command.SELECTALL" />.
/// </param>
public BudgetAdapter( Source source, Provider provider,
    Command commandType = Command.SELECTALL )
    : this( )
{
    _source = source;
    _provider = provider;
    _commandType = commandType;
}
```

### 🔧 Method Documentation Template

```csharp
/// <summary>
/// Creates a provider-specific data adapter.
/// </summary>
/// <param name="provider">
/// The database provider used to construct the adapter.
/// </param>
/// <returns>
/// The adapter associated with the specified provider,
/// or null when creation fails.
/// </returns>
/// <exception cref="ArgumentOutOfRangeException">
/// Thrown when the specified provider is unsupported
/// and validation failures are propagated.
/// </exception>
public DbDataAdapter Create( Provider provider )
{
    // Method implementation.
}
```

> This documentation template illustrates the declaration and documentation structure. The method body and exception contract must be completed according to the actual implementation.

### 🧬 Inherited Documentation

```csharp
/// <inheritdoc />
public DbDataAdapter Create( )
{
    // Method implementation.
}
```

- Use inherited documentation where the base class or interface already establishes a complete contract.
- Supplement inherited documentation when implementation-specific behavior requires additional explanation.
- Do not add constructor inheritance documentation indiscriminately; constructors are not inherited.
- Avoid duplicating inherited documentation without a meaningful reason.

### 🔗 Python-to-C# Documentation Equivalents

| Python Documentation | C# XML Documentation |
| :--- | :--- |
| Module docstring | Source-file header and namespace/type documentation |
| Class docstring | Class `<summary>` and `<remarks>` |
| `Purpose:` | `<summary>` and `<remarks>` |
| `Attributes:` | Individual field and property documentation |
| `Args:` | `<param>` |
| `Returns:` | `<returns>` |
| `Raises:` | `<exception>` |
| Property docstring | `<summary>` and `<value>` |
| Constructor docstring | Constructor `<summary>` and `<param>` |
| Inline code literals | `<c>` |
| Related type references | `<see>` and `<seealso>` |
| Inherited documentation | `<inheritdoc />` |
| Generic parameter documentation | `<typeparam>` |

 

## 🛡️ Argument Validation

> Argument validation shall employ centralized guard clauses that prevent invalid values from entering provider operations, request construction, database operations, and subsequent processing workflows.

### ✅ Validation Conventions

- Centralize required argument validation using the application's `ThrowIf` infrastructure.
- Validate mandatory arguments at public operational interface boundaries.
- Validate arguments before performing database, filesystem, network, or provider operations.
- Pass the argument value and its name to the applicable guard method.
- Use `nameof( argument )` instead of hard-coded parameter-name strings.
- Reject null references when an argument is mandatory.
- Reject empty strings when nonempty text is required.
- Reject whitespace-only strings when nonblank text is required.
- Reject empty collections when the operation requires collection elements.
- Recognize numeric zero as a potentially valid argument.
- Recognize Boolean `false` as a potentially valid argument.
- Enforce provider-specific numeric ranges.
- Validate enumeration values where unsupported values are possible.
- Validate identifiers, connection information, URLs, and filesystem paths where applicable.
- Raise descriptive exceptions identifying invalid arguments.
- Perform validation before assigning invalid arguments to instance state.
- Place operational argument guards inside the method's exception-handling block when using the established `Fail` pattern.
- Preserve valid typed arguments without unnecessary casting.
- Reject invalid values instead of silently correcting them.
- Avoid repeatedly validating values already checked at the appropriate boundary.
- Avoid unnecessary normalization of values originating from controlled sources.
- Keep constructors focused on initialization.
- Validate constructor inputs when necessary to prevent invalid object construction.
- Avoid operational guard clauses in simple property accessors.
- Preserve existing argument contracts and validation semantics.

### 🔍 Required Argument Validation Example

```csharp
ThrowIf.Null( sqlStatement, nameof( sqlStatement ) );
_sqlStatement = sqlStatement;
```

### 📝 Required String Validation Example

```csharp
ThrowIf.Empty( commandText, nameof( commandText ) );
_commandText = commandText;
```

### 🔢 Required Numeric Validation Example

```csharp
ThrowIf.Negative( count, nameof( count ) );
_count = count;
```

> These examples use the established `ThrowIf` naming conventions. The actual guard overloads and their behavior must be verified against the application's validation implementation.

### 📊 Validation Behavior

| Argument Value | Expected Behavior |
| :--- | :--- |
| `null` | Reject when the argument is required. |
| `string.Empty` | Reject when nonempty text is required. |
| `""` | Reject when nonempty text is required. |
| Whitespace-only string | Reject when nonblank text is required. |
| Empty array | Reject when collection elements are required. |
| Empty list | Reject when collection elements are required. |
| Empty dictionary | Reject when mapping entries are required. |
| `0` | Accept when permitted by the argument contract. |
| `0.0` | Accept when permitted by the argument contract. |
| `0M` | Accept when permitted by the argument contract. |
| `false` | Accept when permitted by the argument contract. |
| Negative numeric value | Reject when the supported range excludes negative values. |
| Out-of-range numeric value | Reject when outside the supported range. |
| Undefined enumeration value | Reject when unsupported by the operation. |
| Invalid identifier | Reject when the identifier violates the required format. |
| Invalid connection information | Reject when required connection information is missing or invalid. |
| Valid argument | Continue processing without unnecessary modification. |

### ⚠️ Standard Validation Exceptions

| Exception | Intended Usage |
| :--- | :--- |
| `ArgumentNullException` | A required reference argument is null. |
| `ArgumentException` | An argument violates its documented contract. |
| `ArgumentOutOfRangeException` | An argument is outside the supported range. |
| `InvalidOperationException` | The object's current state prevents the operation. |
| `NotSupportedException` | The requested functionality is unsupported. |
| `ObjectDisposedException` | An operation targets a disposed resource. |

### 🔗 Python-to-C# Validation Equivalents

| Python Convention | C# Convention |
| :--- | :--- |
| `throw_if( 'value', value )` | Appropriate `ThrowIf` guard |
| `throw_if( 'text', text )` | `ThrowIf.Empty( text, nameof( text ) )` |
| Required non-null argument | `ThrowIf.Null( value, nameof( value ) )` |
| Nonnegative numeric argument | `ThrowIf.Negative( value, nameof( value ) )` |
| `ValueError` | Appropriate argument exception |
| `None` | `null` |
| `False` | `false` |
| `self.member = argument` | `_member = argument;` |
| Hard-coded argument name | `nameof( argument )` |

  

## 🔄 Instance-State Management

> Provider wrappers, database adapters, and application service classes shall maintain predictable instance state through explicitly declared members, controlled properties, and validated operational arguments.

### 📦 Instance-Member Conventions

- Declare backing fields corresponding to retained operational parameters.
- Initialize persistent configuration through constructors.
- Reuse inherited members where they already represent the required state.
- Associate operational arguments with corresponding instance members.
- Validate mandatory arguments before retaining them.
- Assign validated arguments directly to instance members.
- Pass retained instance members to wrapped APIs and provider operations.
- Retain current provider configuration.
- Retain current database connection information.
- Retain current SQL statement and command text.
- Retain command objects and provider-specific result objects where appropriate.
- Distinguish persistent configuration from per-operation state.
- Reset previous result state when required before executing a new operation.
- Avoid creating unnecessary duplicate members.
- Avoid shadowing inherited backing fields.
- Avoid assigning shared mutable collections to unrelated instances.
- Preserve valid values without redundant casting or normalization.
- Return retained instance results where appropriate.
- Keep temporary calculation variables local unless later operations require their state.
- Do not convert every local variable into a backing field without an operational requirement.
- Avoid sharing stateful provider instances across concurrent operations unless synchronization is implemented.

### 🔧 Established State-Assignment Pattern

```csharp
_source = source;
_provider = provider;
_commandType = commandType;

_sqlStatement = new SqlStatement( _source, _provider,
    _commandType );

_dataConnection = new BudgetConnection( _source, _provider )
    ?.Create( );

_commandText = _sqlStatement.CommandText;
```

### 🔁 Preferred Operational Sequence

| Order | Operation | Purpose |
| :---: | :--- | :--- |
| 1 | Receive explicitly typed arguments | Establish the public method contract. |
| 2 | Validate required arguments | Reject invalid input. |
| 3 | Assign arguments to instance members | Retain validated operational state. |
| 4 | Construct provider configuration | Prepare the external operation. |
| 5 | Invoke the provider | Execute the requested functionality. |
| 6 | Retain the provider response | Preserve relevant execution state. |
| 7 | Process the response | Produce the application-facing result. |
| 8 | Return the result | Complete the public operation. |
| 9 | Handle operational failures | Report or propagate exceptions according to the contract. |

### 🔗 Python-to-C# State Equivalents

| Python Convention | C# Convention |
| :--- | :--- |
| `self.provider` | `_provider` |
| `self.command_text` | `_commandText` |
| `self.data_connection` | `_dataConnection` |
| `self.result` | `_result` |
| `self.member = argument` | `_member = argument;` |
| `self.client.invoke( )` | `_client.Invoke( );` |
| `@property` | Explicit C# property |
| `__init__` | Constructor |
| `super( ).__init__( )` | `: base( )` |
| Shared initialization helper | Constructor chaining using `: this( )` |

 

## ⚙️ External API and Provider Integration

> External APIs, framework dependencies, database providers, and service integrations shall be encapsulated behind stable application-facing interfaces.

### 🔌 Provider Integration Conventions

- Encapsulate each external provider within an appropriate class.
- Use common interfaces or base classes for interchangeable providers.
- Keep provider-specific implementation details outside consuming application components.
- Centralize provider configuration.
- Store provider selections in typed instance members.
- Use enumerations for finite provider selections.
- Store provider-specific connection settings in appropriate configuration members.
- Assign operational parameters to instance members before invoking wrapped functionality.
- Prefer actual SDK and framework types over unrestricted `object` declarations.
- Use provider-independent abstractions when they preserve the required functionality.
- Construct provider requests before execution.
- Supply explicit arguments when invoking external APIs.
- Use named arguments when they materially improve readability.
- Retain relevant provider responses for subsequent processing.
- Separate provider-response extraction from application result packaging.
- Validate provider-specific arguments and supported operation modes.
- Detect unsuccessful provider operations.
- Translate provider-specific exceptions into the established application error-handling contract.
- Avoid exposing credentials through public method parameters.
- Avoid exposing unnecessary provider implementation details.
- Preserve established provider-specific behavior and default selections.
- Use explicit dispatch when providers require different implementations.

### 🏭 Provider Dispatch Pattern

```csharp
public DbDataAdapter Create( )
{
    try
    {
        switch( _provider )
        {
            case Provider.SQLite:
            {
                return CreateSQLiteAdapter( );
            }
            case Provider.SqlCe:
            {
                return CreateSqlCompactAdapter( );
            }
            case Provider.SqlServer:
            {
                return CreateSqlDataAdapter( );
            }
            case Provider.Excel:
            case Provider.CSV:
            case Provider.Access:
            case Provider.OleDb:
            {
                return CreateOleDbAdapter( );
            }
            default:
            {
                return CreateOleDbAdapter( );
            }
        }
    }
    catch( Exception ex )
    {
        Fail( ex );
        return default( DbDataAdapter );
    }
}
```

> Default provider fallbacks shall be preserved when they are part of the established contract. New implementations shall not silently substitute another provider when an unsupported selection should be rejected.

 

## 🗃️ Database and Data-Access Conventions

> Database operations shall employ typed ADO.NET abstractions, provider encapsulation, predictable command construction, controlled connection management, and appropriate transaction handling.

### 📋 Database Access Requirements

- Use `DbConnection` for provider-independent connection contracts.
- Use `DbCommand` for provider-independent command contracts.
- Use `DbDataAdapter` for provider-independent adapter contracts.
- Use `DbDataReader` for sequential database-result processing.
- Use dedicated connection factories for provider-specific connection construction.
- Use dedicated command factories for provider-specific command construction.
- Use dedicated SQL statement classes for query construction.
- Retain SQL statement objects separately from command-text strings.
- Use typed enumerations for supported database providers.
- Use typed enumerations for supported command operations.
- Use dictionaries for named query parameters where appropriate.
- Use typed collections for field and column selections.
- Use parameterized SQL for externally supplied values.
- Do not concatenate untrusted values directly into SQL statements.
- Validate dynamically supplied table and column identifiers.
- Preserve database null semantics using `DBNull.Value` where required.
- Use transactions for operations requiring atomicity.
- Commit successful transactions explicitly.
- Roll back failed transactions where appropriate.
- Dispose owned connections, commands, readers, and transactions deterministically.
- Do not dispose externally owned database resources without an explicit ownership contract.
- Avoid unnecessary database connections and repeated command construction.
- Do not silently discard database exceptions.
- Preserve provider-specific behavior where required by the existing implementation.

### 📊 Database Type Equivalents

| Responsibility | Preferred Type |
| :--- | :--- |
| Database connection | `DbConnection` |
| Database command | `DbCommand` |
| Data adapter | `DbDataAdapter` |
| Data reader | `DbDataReader` |
| Database transaction | `DbTransaction` |
| Database parameter | `DbParameter` |
| SQL statement contract | `ISqlStatement` |
| Command factory contract | `IBudgetCommand` |
| Tabular result | `DataTable` |
| Relational result collection | `DataSet` |
| Individual data record | `DataRow` |
| Database null value | `DBNull.Value` |

### 📑 Adapter Configuration

```csharp
MissingSchemaAction = MissingSchemaAction.AddWithKey;
MissingMappingAction = MissingMappingAction.Passthrough;
ContinueUpdateOnError = true;
AcceptChangesDuringFill = true;
AcceptChangesDuringUpdate = true;
ReturnProviderSpecificTypes = true;
```

> These values represent the existing `BudgetAdapter` configuration. They shall not be imposed indiscriminately on unrelated adapters because schema handling, update behavior, and error continuation depend on the operation's requirements.

 

## 🚨 Exception-Handling Conventions

> Exception handling shall employ a consistent, structured pattern that captures operational failures, identifies their origin, records relevant error information, and reports or propagates failures according to the public application contract.

### ⚙️ General Exception-Handling Requirements

- Encapsulate operational method bodies within `try-catch` blocks where appropriate.
- Use the established `Fail( ex )` infrastructure for centralized exception reporting.
- Use `ex` as the caught exception variable.
- Catch specific exception types when specialized recovery or reporting is required.
- Use `catch( Exception ex )` at established operational error-handling boundaries.
- Keep argument validation within the operational exception-handling block where required by the application architecture.
- Preserve the original exception object when reporting failures.
- Preserve the original stack trace when rethrowing exceptions.
- Use `throw;` when propagating the currently handled exception.
- Do not use `throw ex;` when preserving the original stack trace is required.
- Include the original exception as an inner exception when wrapping it in another exception type.
- Return a documented fallback value when the public method contract requires one.
- Propagate exceptions when the public method contract requires failure propagation.
- Do not silently suppress exceptions.
- Avoid reporting the same exception repeatedly across multiple application layers.
- Avoid unnecessary exception wrapping.
- Avoid unnecessary exception handling in simple constructors and properties.
- Use `finally` when explicit cleanup must occur regardless of operation outcome.
- Prefer `using` statements or declarations for disposable resources.
- Use descriptive error messages rather than unexplained error codes.
- Preserve existing centralized logging and error-reporting functionality.
- Ensure exception documentation reflects exceptions that actually escape the method.
- Ensure fallback values are documented accurately.
- Never return a null `Task` from an asynchronous method contract.

### 🧾 Exception Infrastructure

| Member | Responsibility |
| :--- | :--- |
| `Exception ex` | Captures the original operational exception. |
| `Fail( ex )` | Delegates exception reporting to centralized application infrastructure. |
| `ex.Message` | Provides the exception message. |
| `ex.StackTrace` | Provides available stack-trace information. |
| `ex.InnerException` | Identifies an underlying exception where available. |
| `ex.Source` | Identifies the available originating component. |
| `ex.TargetSite` | Identifies the available method associated with the exception. |
| `throw;` | Propagates the current exception while preserving its stack trace. |
| `default( TResult )` | Returns the default value of the declared result type. |
| `finally` | Executes cleanup regardless of success or failure. |

### 🔧 Established Exception-Handling Pattern

```csharp
public DbDataAdapter Create( )
{
    try
    {
        return CreateSQLiteAdapter( );
    }
    catch( Exception ex )
    {
        Fail( ex );
        return default( DbDataAdapter );
    }
}
```

### 🔍 Guarded Operational Method Pattern

```csharp
public DbDataAdapter Create( ISqlStatement sqlStatement )
{
    try
    {
        ThrowIf.Null( sqlStatement, nameof( sqlStatement ) );
        _sqlStatement = sqlStatement;
        _source = _sqlStatement.Source;
        _provider = _sqlStatement.Provider;
        _commandText = _sqlStatement.CommandText;
        return Create( );
    }
    catch( Exception ex )
    {
        Fail( ex );
        return default( DbDataAdapter );
    }
}
```

### ↗️ Exception Propagation Pattern

Use the following pattern when the application contract requires the caller to receive the original exception.

```csharp
try
{
    return CreateSQLiteAdapter( );
}
catch( Exception ex )
{
    Fail( ex );
    throw;
}
```

### 📦 Exception Wrapping Pattern

Use exception wrapping only when an additional exception type provides meaningful application-level context.

```csharp
try
{
    return CreateSQLiteAdapter( );
}
catch( Exception ex )
{
    throw new InvalidOperationException(
        "The database adapter could not be created.", ex );
}
```

### 📊 Default Return Conventions

| Return Type | Default or Fallback Example |
| :--- | :--- |
| Reference type | `default( DbDataAdapter )` |
| String requiring an empty fallback | `string.Empty` |
| Boolean | `default( bool )` |
| Integer | `default( int )` |
| Decimal | `default( decimal )` |
| Nullable value type | `default( int? )` |
| Enumeration | `default( Provider )` |
| Array requiring an empty result | `Array.Empty<string>( )` |
| Enumerable requiring an empty result | `Enumerable.Empty<string>( )` |
| List requiring an empty result | `new List<string>( )` |
| Dictionary requiring an empty result | `new Dictionary<string, object>( )` |
| Task without a result | `Task.CompletedTask` |
| Task containing a fallback result | `Task.FromResult( default( TResult ) )` |

- Select fallback values according to the actual return contract.
- Do not treat null and empty collections as interchangeable.
- Do not treat zero as a universal failure indicator.
- Do not use default enumeration values unless they are valid or documented.
- Do not use `default( Task<TResult> )` as an asynchronous failure result.
- Prefer explicit failure propagation when returning a default value would conceal a meaningful operational failure.

### 🔗 Python-to-C# Exception Equivalents

| Python Convention | C# Convention |
| :--- | :--- |
| `try:` | `try` block |
| `except Exception as e:` | `catch( Exception ex )` |
| `Error( e )` | Application exception-reporting or wrapping infrastructure |
| `Logger( ).write( exception )` | `Fail( ex )` or established centralized logger |
| `raise` | `throw;` |
| `raise exception` | Throw a newly created exception or use `throw;` for the current exception |
| `finally:` | `finally` block |
| `ValueError` | `ArgumentException` or related exception |
| `NotImplementedError` | `NotImplementedException` |
| `return None` | `return null;` or an appropriate typed default |
| `with` | `using` statement or declaration |

 

## ⏳ Asynchronous Programming Conventions

> Asynchronous methods shall establish predictable task-based contracts, accurately represent execution behavior, and preserve exception and cancellation semantics.

### ⚡ Asynchronous Execution Requirements

- Use the `Async` suffix for methods exposing asynchronous functionality.
- Use `Task<TResult>` for asynchronous operations returning values.
- Use `Task` for asynchronous operations that do not return values.
- Use `async` and `await` when invoking genuinely asynchronous operations.
- Prefer provider-native asynchronous methods for database, network, and filesystem operations.
- Do not describe synchronous execution as asynchronous merely because it returns a `Task`.
- Use `Task.FromResult( )` when adapting an already available result to a task-based interface.
- Use `Task.CompletedTask` for successfully completed operations without a result.
- Use `TaskCompletionSource<TResult>` when adapting externally controlled completion or callback-based operations.
- Avoid unnecessary `TaskCompletionSource<TResult>` instances for immediately available results.
- Avoid unnecessary asynchronous wrappers around synchronous operations.
- Never return a null task.
- Preserve exceptions through faulted tasks or documented fallback results.
- Use `CancellationToken` when the operation supports cancellation.
- Propagate cancellation to underlying asynchronous APIs.
- Avoid blocking asynchronous operations using `.Result` or `.Wait( )` unless explicitly justified.
- Avoid `async void` except for appropriate event handlers.
- Preserve application-specific UI-thread requirements.
- Document whether an operation performs asynchronous I/O or merely returns a completed task.
- Do not claim concurrent execution unless concurrency is actually implemented.

### 🔧 Task-Based Interface Example

The following example adapts the synchronous `Create( )` operation to a task-based interface.

```csharp
/// <summary>
/// Returns a task containing the configured
/// database adapter.
/// </summary>
/// <remarks>
/// Adapter creation is performed synchronously.
/// The resulting adapter is returned through
/// an already completed task.
/// </remarks>
/// <returns>
/// A completed task containing the adapter,
/// or null as the task result when creation fails.
/// </returns>
public Task<DbDataAdapter> CreateAsync( )
{
    return Task.FromResult( Create( ) );
}
```

### 📋 Asynchronous Return Contracts

| Operation | Preferred Return Type |
| :--- | :--- |
| Operation returning a database adapter | `Task<DbDataAdapter>` |
| Operation returning a database connection | `Task<DbConnection>` |
| Operation returning a record collection | `Task<List<T>>` |
| Operation returning a success indicator | `Task<bool>` |
| Operation returning an affected-record count | `Task<int>` |
| Operation returning no value | `Task` |
| Asynchronous event handler | `async void` |
| Asynchronous sequence where supported | `IAsyncEnumerable<T>` |

### 🛡️ Asynchronous Failure Semantics

- A task-based method shall return a valid task object.
- A successful task shall contain the expected result.
- A fallback task may contain a documented default result.
- An unsuccessful operation may return a faulted task.
- A canceled operation shall preserve cancellation semantics.
- A null task is not an acceptable representation of an unsuccessful operation.

 

## ♻️ Resource Management

> Managed and unmanaged resources shall be released deterministically according to their ownership, lifecycle, and application requirements.

### 📦 Resource-Management Requirements

- Use `using` statements or declarations for owned `IDisposable` resources.
- Use `await using` for owned `IAsyncDisposable` resources where applicable.
- Use `IDisposable` when a class owns disposable resources requiring explicit cleanup.
- Use `IAsyncDisposable` when resource cleanup requires asynchronous execution.
- Dispose database connections when their owning operation is complete.
- Dispose database commands and readers when their owning operation is complete.
- Dispose streams and filesystem handles after processing.
- Preserve externally owned resources unless ownership has explicitly transferred.
- Avoid disposing shared provider clients prematurely.
- Avoid retaining unnecessary database connections.
- Close resources explicitly when the provider contract requires closure.
- Use `finally` when cleanup cannot be represented adequately by a `using` declaration.
- Avoid unnecessary finalizers.
- Document resource ownership and disposal responsibilities.
- Avoid accessing disposed resources.
- Preserve existing application lifecycle and disposal architecture.

### 🔧 Using Declaration Pattern

```csharp
using var _command = _dataConnection.CreateCommand( );

_command.CommandText = _commandText;

using var _reader = _command.ExecuteReader( );

while( _reader.Read( ) )
{
    // Process the current data record.
}
```

### 📋 Resource Ownership

| Resource | General Ownership Requirement |
| :--- | :--- |
| Connection created internally | Dispose when the owning operation or instance completes. |
| Connection supplied by the caller | Preserve unless ownership is explicitly transferred. |
| Command created internally | Dispose after execution. |
| Data reader | Dispose after enumeration. |
| Stream opened internally | Dispose after processing. |
| Shared provider client | Preserve according to its configured lifecycle. |
| Transaction | Commit or roll back, then dispose according to ownership. |

 

## ⚙️ Configuration and Credential Management

> Application configuration and provider credentials shall be centralized, explicitly managed, and separated from operational method arguments.

### 🔑 Configuration Requirements

- Centralize application configuration within the established configuration infrastructure.
- Obtain API credentials and sensitive configuration from approved environment variables or secret-management systems.
- Avoid embedding credentials directly within source code.
- Avoid embedding sensitive connection strings in public repositories.
- Assign provider configuration to instance members during initialization.
- Assign provider credentials to appropriately scoped members.
- Do not expose provider credentials through ordinary operational method parameters.
- Use typed configuration values where practical.
- Preserve established provider identifiers and endpoint configuration.
- Store default timeout settings in configuration members.
- Store connection configuration separately from SQL command text.
- Preserve application-specific configuration hierarchies.
- Avoid repeatedly retrieving unchanged configuration during ordinary processing.
- Avoid logging API keys, passwords, authentication tokens, or sensitive connection information.
- Fail predictably when required configuration is unavailable.
- Preserve existing environment and deployment configuration.

### 📋 Configuration Categories

| Category | Responsibility |
| :--- | :--- |
| Provider configuration | Identifies the external provider. |
| Connection configuration | Establishes database connectivity. |
| Credential configuration | Supplies authentication information securely. |
| Request configuration | Defines endpoints, timeouts, and operational settings. |
| Application configuration | Defines application-wide defaults and behavior. |
| Runtime configuration | Defines environment-specific operational settings. |

 

## 🔎 Static Analysis and Inspection Attributes

> Static-analysis tools shall support the established application architecture rather than automatically dictate unnecessary structural changes.

### 🧰 Inspection Requirements

- Preserve established ReSharper and compiler inspection attributes where they remain applicable.
- Use `SuppressMessage` attributes for intentional and justified design decisions.
- Scope suppression attributes to the narrowest appropriate declaration.
- Avoid globally disabling inspections without a documented requirement.
- Do not suppress meaningful defects merely to eliminate warnings.
- Preserve intentional block-bodied methods when they are part of the coding standard.
- Preserve expanded property accessors when they support the established architecture.
- Preserve intentional constructor chaining.
- Preserve class extensibility where inheritance remains an architectural requirement.
- Do not automatically convert classes to `sealed` when extensibility must be retained.
- Do not automatically reduce member accessibility when public contracts require the existing visibility.
- Do not automatically convert switch statements to switch expressions when explicit blocks are preferred.
- Remove obsolete suppression attributes only when they no longer apply.
- Review analyzer recommendations against the actual architectural requirements.

### 📋 Representative ReSharper Attributes

```csharp
[ SuppressMessage( "ReSharper", "MemberCanBePrivate.Global" ) ]
[ SuppressMessage( "ReSharper", "MemberCanBeInternal" ) ]
[ SuppressMessage( "ReSharper", "ClassCanBeSealed.Global" ) ]
[ SuppressMessage( "ReSharper", "ConvertSwitchStatementToSwitchExpression" ) ]
[ SuppressMessage( "ReSharper", "RedundantBaseConstructorCall" ) ]
public class BudgetAdapter : AdapterBase, IBudgetAdapter
{
}
```

### 🛠️ Inspection Suppression Responsibilities

| Inspection | Potential Justification |
| :--- | :--- |
| `MemberCanBePrivate.Global` | Public member visibility is intentionally retained. |
| `MemberCanBeInternal` | External assembly consumers require member accessibility. |
| `ClassCanBeSealed.Global` | The class is intentionally extensible. |
| `ConvertSwitchStatementToSwitchExpression` | Explicit switch blocks are part of the established coding standard. |
| `RedundantBaseConstructorCall` | Explicit base constructor invocation is retained for structural consistency. |

> These attributes shall be applied only when their associated inspection suppression is relevant to the documented member.

 

## 🧹 Code Preservation and Maintainability

> Existing source code shall remain the authoritative baseline when repairing, extending, or refactoring application functionality.

### 🔒 Source-Code Preservation Requirements

- Examine the complete existing implementation before proposing changes.
- Examine relevant constructors, callers, interfaces, and inherited functionality.
- Examine configuration dependencies before modifying provider integration.
- Preserve existing source-file headers.
- Preserve existing copyright notices.
- Preserve relevant source-code comments.
- Preserve established XML documentation while correcting inaccuracies.
- Preserve existing public method names and signatures unless a demonstrated correction requires modification.
- Preserve established class names and namespace organization.
- Preserve existing inheritance relationships.
- Preserve interface implementations.
- Preserve existing property accessibility.
- Preserve established backing-field names.
- Preserve constructor overloads and their intended functionality.
- Preserve provider-specific branches and supported operations.
- Preserve existing application configuration.
- Preserve existing exception reporting and logging infrastructure.
- Preserve resource ownership and disposal behavior.
- Avoid unnecessary dependency changes.
- Avoid unnecessary helper methods.
- Avoid unnecessary casts and normalization.
- Avoid redundant validation.
- Avoid unused parameters and members.
- Avoid unnecessary restructuring of functioning code.
- Avoid replacing explicit implementation patterns solely to satisfy generic formatting recommendations.
- Avoid speculative fixes unsupported by the existing implementation.
- Correct demonstrated defects without altering unrelated functionality.
- Ensure all generated replacements are complete and internally consistent.

### 🔬 Source-Code Review Requirements

Before modifying an existing class:

1. Identify the class's responsibilities.
2. Identify implemented interfaces.
3. Identify inherited members and base-class responsibilities.
4. Inventory constructors and constructor overloads.
5. Identify public methods and property contracts.
6. Identify dependencies and provider integrations.
7. Identify retained instance state.
8. Identify existing validation behavior.
9. Identify existing exception-handling behavior.
10. Identify resource ownership and disposal behavior.
11. Identify synchronous and asynchronous execution contracts.
12. Identify confirmed defects and distinguish them from speculative concerns.
13. Determine the minimum changes required.
14. Verify that existing functionality remains available.
15. Verify that documentation reflects the resulting implementation.

 

## ✅ Implementation Audit Checklist

> Every generated class, method, or source-file replacement shall be reviewed against the following coding and functionality requirements.

### 📁 Source Organization

- [ ] Source-file header is present and accurate.
- [ ] Copyright and licensing information are preserved.
- [ ] Namespace organization is consistent.
- [ ] Required `using` directives are present.
- [ ] Unnecessary dependencies have not been introduced.

### 🎨 Formatting

- [ ] Four-space indentation is consistent.
- [ ] Allman braces are used.
- [ ] Method-call whitespace follows the established convention.
- [ ] Generic type declarations follow the established convention.
- [ ] Property accessors follow the established convention.
- [ ] Control-flow blocks are explicitly delimited.
- [ ] Constructor chaining is formatted consistently.

### 🏷️ Naming

- [ ] Class names use PascalCase.
- [ ] Interface names use the `I` prefix.
- [ ] Method and property names use PascalCase.
- [ ] Parameters use camelCase.
- [ ] Backing fields use underscore-prefixed camelCase.
- [ ] Local variables use underscore-prefixed camelCase.
- [ ] Asynchronous methods use the `Async` suffix where applicable.

### 🏗️ Architecture

- [ ] Existing inheritance relationships are preserved.
- [ ] Existing interfaces are preserved.
- [ ] Data members are declared appropriately.
- [ ] Property access modifiers are appropriate.
- [ ] Constructor initialization is complete.
- [ ] Constructor overloads remain functional.
- [ ] Shared initialization is not unnecessarily duplicated.
- [ ] No inherited members are unnecessarily redeclared.
- [ ] Existing public functionality remains available.

### 🔤 Type Safety

- [ ] Method parameters have explicit types.
- [ ] Method return types are explicitly declared.
- [ ] Collection element types are appropriate.
- [ ] Nullable values are represented accurately.
- [ ] Provider-specific types are used where appropriate.
- [ ] Unnecessary casts have been eliminated.
- [ ] Financial calculations use appropriate numeric types.

### 📚 Documentation

- [ ] Classes and interfaces have meaningful XML documentation.
- [ ] Constructors are documented.
- [ ] Fields and properties are documented.
- [ ] All methods are documented.
- [ ] Parameter documentation matches actual parameter names.
- [ ] Return documentation matches actual behavior.
- [ ] Exception documentation matches propagated exceptions.
- [ ] Nullable and fallback return values are documented.
- [ ] Inherited documentation is used appropriately.
- [ ] No empty documentation sections remain.

### 🛡️ Validation

- [ ] Mandatory operational arguments are validated.
- [ ] Established `ThrowIf` methods are used where applicable.
- [ ] Argument names are identified using `nameof( )`.
- [ ] Relevant type and range constraints are enforced.
- [ ] Valid zero and Boolean values are preserved.
- [ ] Unsupported enumeration values are handled appropriately.
- [ ] Redundant validation is avoided.
- [ ] Invalid arguments are not silently normalized.

### 🔄 Instance-State Management

- [ ] Operational arguments are assigned to appropriate instance members.
- [ ] Wrapped APIs receive retained configuration members.
- [ ] Constructor defaults are preserved.
- [ ] Relevant response and result state is retained.
- [ ] Previous state is reset where required.
- [ ] Unnecessary duplicate members are avoided.
- [ ] No invalid or stale state is unintentionally introduced.

### 🚨 Exception Handling

- [ ] Operational exception handling is present where required.
- [ ] Existing `Fail( ex )` infrastructure is preserved.
- [ ] Exceptions are not silently suppressed.
- [ ] Failure return values match documented contracts.
- [ ] Propagated exceptions retain original stack traces.
- [ ] Exception wrapping preserves inner exceptions.
- [ ] Exceptions are not reported unnecessarily at multiple layers.

### ⏳ Asynchronous Execution

- [ ] Asynchronous methods return valid task objects.
- [ ] No method returns a null task.
- [ ] Asynchronous behavior is documented accurately.
- [ ] Provider-native asynchronous operations are used where appropriate.
- [ ] Cancellation is preserved where supported.
- [ ] Unnecessary task-completion objects are avoided.

### ♻️ Resource Management

- [ ] Disposable resources have appropriate ownership.
- [ ] Internally owned resources are disposed.
- [ ] Externally owned resources are preserved.
- [ ] Database connections and commands are managed appropriately.
- [ ] Transactions are committed or rolled back appropriately.
- [ ] Resource cleanup occurs on success and failure.

### 🔍 Functional Preservation

- [ ] All referenced variables and members exist.
- [ ] All referenced methods exist.
- [ ] All required dependencies are available.
- [ ] All supported provider branches remain available.
- [ ] No constructor parameters are unintentionally ignored.
- [ ] Existing public interfaces remain compatible.
- [ ] No unrelated functionality has been removed.
- [ ] No unnecessary architectural changes have been introduced.
- [ ] Existing operational behavior has been preserved unless an explicit correction requires modification.

 

## 🔗 Python-to-C# Convention Reference

> The following table establishes the functional relationship between the Python and C# coding standards.

| Category | Python Convention | C# Convention |
| :--- | :--- | :--- |
| Source-file documentation | Module docstring | Source-file header and XML documentation |
| Module organization | Python module | Namespace and source file |
| Dependencies | `import` | `using` |
| Class naming | `PascalCase` | `PascalCase` |
| Interface contract | Abstract base class or protocol | `IInterface` |
| Method naming | `snake_case` | `PascalCase` |
| Property naming | `snake_case` | `PascalCase` |
| Parameter naming | `snake_case` | `camelCase` |
| Backing fields | `self.member` | `_member` |
| Local variables | `snake_case` | `_camelCase` |
| Constants | `UPPER_SNAKE_CASE` | `PascalCase` for new constants |
| Indentation | Tabs | Four spaces |
| Scope delimiters | Indentation | Allman braces |
| Constructor | `__init__` | Class-named constructor |
| Base initialization | `super( ).__init__( )` | `: base( )` |
| Constructor chaining | Shared initialization logic | `: this( )` |
| Inheritance | `class Child( Parent )` | `class Child : Parent` |
| Property | `@property` | `get` and `set` accessors |
| Controlled mutation | Property setter convention | Restricted setter accessibility |
| Static typing | Type annotations | Explicit type declarations |
| Nullable value | `None` | `null` |
| Nullable type | `Optional[ T ]` | `T?` where applicable |
| Boolean values | `True`, `False` | `true`, `false` |
| Integer | `int` | `int` or `long` |
| Floating-point number | `float` | `double` |
| Financial value | `Decimal` | `decimal` |
| String | `str` | `string` |
| List | `List[ T ]` | `List<T>` |
| Dictionary | `Dict[ K, V ]` | `Dictionary<TKey, TValue>` |
| Set | `set[ T ]` | `HashSet<T>` |
| General object | `object` | `object` |
| Heterogeneous value | `Any` | `object` or justified `dynamic` |
| Argument validation | `throw_if` | `ThrowIf` |
| Argument identification | Argument-name string | `nameof( argument )` |
| Instance assignment | `self.member = argument` | `_member = argument;` |
| Operational call | `self.fetch( )` | `Fetch( );` |
| Exception block | `try-except` | `try-catch` |
| Exception variable | `e` | `ex` |
| Error reporting | `Error` and `Logger` | `Fail( ex )` or centralized logger |
| Exception propagation | `raise` | `throw;` |
| Cleanup | `finally` | `finally` |
| Resource context | `with` | `using` |
| Default return | `None` | `default( TResult )` |
| Class documentation | Google-style docstring | XML documentation |
| Operational purpose | `Purpose:` | `<summary>` and `<remarks>` |
| Member documentation | `Attributes:` | Individual member XML documentation |
| Parameter documentation | `Args:` | `<param>` |
| Return documentation | `Returns:` | `<returns>` |
| Exception documentation | `Raises:` | `<exception>` |
| Property documentation | Property docstring | `<summary>` and `<value>` |
| Public introspection | `__dir__` | Public members, interfaces, and reflection |
| Abstract operation | `NotImplementedError` | Abstract member or `NotImplementedException` |
| Async operation | `async def` | `async Task` or `async Task<TResult>` |
| Inspection suppression | Tool-specific comments or configuration | `SuppressMessage` attributes |
| Documentation generation | MkDocs and mkdocstrings | XML documentation and DocFX-compatible tooling |

 

## ⚠️ Reference Implementation Considerations

> Existing implementation details shall be evaluated against their intended behavior before being adopted as universal coding conventions.

The following considerations arise from the reference `BudgetAdapter.cs` implementation.

| Observation | Required Consideration |
| :--- | :--- |
| Empty class-level `<summary>` element | Supply meaningful class documentation. |
| Constructor accepting `sqlText` without using it | Ensure constructor arguments participate in their documented initialization workflow. |
| Inconsistent assignment of `_commandType` | Ensure retained command state reflects the selected operation. |
| Arguments passed directly to wrapped constructors | Prefer retained instance members where those members represent the arguments. |
| `TaskCompletionSource<DbDataAdapter>` completed immediately | Use a simpler completed-task representation when appropriate. |
| `default( Task<DbDataAdapter> )` returned on failure | Return a valid task containing a documented fallback or failure. |
| Synchronous adapter creation exposed through `CreateAsync` | Document synchronous execution accurately or implement genuine asynchronous behavior. |
| Default dispatch to the OLE DB provider | Preserve only where this fallback is intentional and documented. |
| `ContinueUpdateOnError = true` | Ensure subsequent error inspection satisfies the operation's requirements. |
| Repeated inherited documentation on constructors | Use constructor-specific documentation rather than relying on inherited documentation. |
| Restricted property setters | Preserve when they reflect intentional encapsulation. |
| Inherited backing fields | Do not duplicate fields already supplied by the base class. |

These observations identify source-level considerations. They do not authorize unrelated architectural changes or establish runtime defects without reviewing the associated base classes, interfaces, factories, and consuming application code.

 

## 🏁 Summary

> The preceding coding conventions establish a consistent C# development standard centered on explicit object-oriented architecture, strong typing, controlled encapsulation, comprehensive documentation, predictable method contracts, centralized validation, structured exception handling, and maintainable provider integration.

| Category | Established Standard |
| :--- | :--- |
| 📁 Source organization | Structured source files with comprehensive assembly information |
| 🎨 Formatting | Allman braces, four-space indentation, and project-specific whitespace |
| 🏷️ Naming | PascalCase public identifiers and underscore-prefixed camelCase backing fields |
| 🏗️ Architecture | Object-oriented inheritance and interface-based encapsulation |
| 🔐 Accessibility | Explicit access modifiers and controlled property mutation |
| 🔤 Type safety | Explicit types, generics, and strongly typed contracts |
| 📚 Documentation | Comprehensive C# XML documentation |
| 🛡️ Validation | Centralized `ThrowIf` guard-clause validation |
| 🔄 State management | Explicit instance-member assignment and retention |
| ⚙️ Provider integration | Dedicated provider wrappers and stable interfaces |
| 🗃️ Data access | Typed ADO.NET abstractions and provider encapsulation |
| 🚨 Exception handling | Centralized `Fail( ex )` reporting and documented failure contracts |
| ⏳ Asynchronous execution | Valid task-based contracts and accurate execution semantics |
| ♻️ Resource management | Deterministic cleanup and documented resource ownership |
| 🔑 Configuration | Centralized configuration and secure credential management |
| 🔎 Static analysis | Intentional and appropriately scoped inspection suppressions |
| 🧹 Maintainability | Minimal changes grounded in authoritative source implementations |
| ✅ Quality assurance | Complete structural, contractual, and functional verification |

These conventions shall serve as the baseline for maintaining consistent, readable, inspectable, strongly typed, and maintainable C# source code across application modules, class libraries, database adapters, framework integrations, provider implementations, and application service layers.
