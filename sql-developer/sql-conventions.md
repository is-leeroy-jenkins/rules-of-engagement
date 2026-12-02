# 🗃️ SQL Conventions

## 📖 Overview

These conventions establish SQL and procedural SQL capitalization, query organization, database object naming, parameter handling, and maintainable data-access practices.

## 📋 Source and Interpretation

`DBN-SQL` and `DBN-PSQL` (XML lines 3–26). Case options are enabled in both. Formatting is disabled in both; only DBN-SQL stores the three detailed layout preferences. The `:fiscalyear` example uses a named bind placeholder supported by some drivers; adapt it to the target database.

Throughout this document, **Source-derived** denotes an explicit exported setting (or its interpreted formatter behavior). **Recommended** denotes a proposed extension of the Rules of Engagement, not a setting established by the XML. Preserve existing public contracts and intentional formatting when modifying existing applications.

---

## 🎨 Formatting and Whitespace

| Convention | Example or behavior | Basis |
| :--- | :--- | :--- |
| Preferred margin | 100 characters | Source-derived |
| Keywords | Lowercase: `select`, `from`, `where`, `join` | Source-derived |
| Functions | Lowercase: `sum`, `count`, `coalesce` | Source-derived |
| Parameters | Lowercase names; preserve binding compatibility | Source-derived |
| Data types | Lowercase: `decimal`, `varchar`, `integer` | Source-derived |
| Database objects | Preserve existing capitalization and identifiers | Source-derived |
| Statement spacing | `one_line` stored setting; formatter disabled | Source-derived |
| Clause wrapping | Chop down if statement is long; formatter disabled | Source-derived |
| List wrapping | Chop down if not single; formatter disabled | Source-derived |
| Indentation | Four spaces for continuation clauses | Recommended |
| Statement termination | Semicolon where supported by dialect | Recommended |
| Comma placement | Trailing commas between list elements, not after final item | Recommended |

---

## 🏛️ Representative Example

The following illustrative example combines the source-derived preferences with the recommended conventions. It is not a formatter-generated acceptance test.

```sql
-- Purpose: Summarize obligations by fiscal year and fund.
select
    b.FiscalYear,
    b.FundCode,
    sum( b.Obligations ) as TotalObligations
from BudgetExecution as b
where b.FiscalYear = :fiscalyear
group by
    b.FiscalYear,
    b.FundCode
order by
    b.FiscalYear,
    b.FundCode;
```

---

## 📁 Source-File Organization

**Recommended.** Use `.sql` files for schema definitions, migrations, reusable queries, views, and procedures. Include a purpose header and identify the intended database dialect. Separate DDL, DML, and administrative scripts where practical.

---

## 🏷️ Naming Conventions

**Source-derived:** Preserve existing database object names and case. Lowercase keywords, functions, parameters, and data types.

**Recommended:** Use descriptive aliases and consistent new-object naming within the existing schema. Do not rename tables, columns, views, or quoted identifiers merely to enforce a style. Preserve case-sensitive parameter bindings and user-defined function names where the dialect requires it.

---

## 🏗️ Query Architecture

**Recommended.** Separate logical clauses, use explicit join conditions, qualify ambiguous column names, avoid `select *` in stable application interfaces, and prefer readable common table expressions where they simplify complex queries. Preserve aggregation grain, null behavior, join cardinality, and ordering semantics.

---

## 🔤 Types and Financial Data

**Recommended.** Use explicit schema types and appropriate decimal precision for monetary data. Avoid converting already typed values unnecessarily. Use dialect-appropriate date and timestamp types; preserve database null semantics.

---

## 📚 Documentation Conventions

**Recommended.** Use `--` comments and `/* ... */` for substantive explanations. Document query purpose, source tables, expected parameters, result grain, assumptions, and non-obvious calculations. Preserve existing comments and schema contracts.

---

## 🛡️ Validation and Security

**Recommended.** Bind external values using database parameters. Validate dynamic identifiers against an approved set. Do not concatenate untrusted input into executable SQL. Use appropriate privileges and transaction boundaries. Parameter placeholder syntax is dialect- and driver-dependent.

---

## 🚨 Transactions and Error Handling

**Recommended.** Use transactions for atomic multi-statement changes. Commit only when the operation succeeds and roll back on failure. Use dialect-specific exception handling for stored procedures where available. Avoid silently swallowing errors. Verify affected row counts when required.

---

## 🔎 Performance and Functional Preservation

**Recommended.** Review execution plans for material performance changes. Preserve indexes, predicates, and existing result contracts. Do not add optimizer hints or alter isolation levels without evidence of need.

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
<DBN-PSQL>
    <case-options enabled="true">
      <option name="KEYWORD_CASE" value="lower" />
      <option name="FUNCTION_CASE" value="lower" />
      <option name="PARAMETER_CASE" value="lower" />
      <option name="DATATYPE_CASE" value="lower" />
      <option name="OBJECT_CASE" value="preserve" />
    </case-options>
    <formatting-settings enabled="false" />
  </DBN-PSQL>
<DBN-SQL>
    <case-options enabled="true">
      <option name="KEYWORD_CASE" value="lower" />
      <option name="FUNCTION_CASE" value="lower" />
      <option name="PARAMETER_CASE" value="lower" />
      <option name="DATATYPE_CASE" value="lower" />
      <option name="OBJECT_CASE" value="preserve" />
    </case-options>
    <formatting-settings enabled="false">
      <option name="STATEMENT_SPACING" value="one_line" />
      <option name="CLAUSE_CHOP_DOWN" value="chop_down_if_statement_long" />
      <option name="ITERATION_ELEMENTS_WRAPPING" value="chop_down_if_not_single" />
    </formatting-settings>
  </DBN-SQL>
```
