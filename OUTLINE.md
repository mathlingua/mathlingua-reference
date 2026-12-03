# The Mathlingua Reference — Outline

The Mathlingua Reference is organized as a concise, progressive technical
reference: a tutorial introduction followed by self-contained chapters covering
every part of the language and the `mlg` toolchain, ending with a compact
reference summary.

- **Preface** (`preface.mlg`) — Purpose, design philosophy, and guide to the book.
- **Tutorial Introduction** (`tutorial/`)
  - **Getting Started** (`getting_started.mlg`) — Initializing a collection, writing a first document, checking, and viewing.
  - **Declarations and Definitions** (`declarations_and_definitions.mlg`) — `Declares:`, `Defines:`, structured tuples, and documentation templates.
  - **Subtypes and Refinements** (`refinements_and_subtypes.mlg`) — `extends:`, `Refines:`, composite refinements, and tuple component refinements.
  - **Propositions and Proofs** (`propositions_and_proofs.mlg`) — `Theorem:`, `given:`/`where:`/`then:`, and checked prose proofs.
- **Collections and Document Layout** (`collections/`)
  - **Collections and `mlg.json`** (`collections_and_config.mlg`) — Directory layout, `mlg.json`, `toc`, `_preface_.mlg`, and global scope.
  - **Document Layout and Constructs** (`document_structure.mlg`) — Headings, top-level construct kinds, sections, indentation, comments, quoted text, and `Id:`.
- **Forms, Types, and Operators** (`formulations/`)
  - **Names, Placeholders, and Forms** (`lexical_forms.mlg`) — Identifiers, backtick stropping, `x_`/`x__`, structured forms, and variadics.
  - **Declarations, Bindings, and Equality** (`declarations_and_equality.mlg`) — `::=`, `:=`, `=`, and `!=`.
  - **Types and Specifications** (`types_and_specifications.mlg`) — `is`, variadic `is`, `is?`, `via`, and structural literal types.
  - **Operators and Specification Operators** (`operators.mlg`) — Standard, special, named (`|op|`), colon-directed, quoted (`"in"`), and infix (`\:op:/`) operators.
  - **Precedence and Associativity** (`precedence.mlg`) — Complete 11-level precedence table and invisible grouping `(. ... .)`.
  - **Labels and References** (`labels.mlg`) — Unified labels (`[label]`, `. [label]:`, `[:label:]`, `''quote''[:label:]`) and `(:label:)`.
- **Expressions, Headings, and Aliases** (`expressions/`)
  - **Command, Refined, and Infix Expressions** (`command_expressions.mlg`) — Commands, `#using`, `..` member access, refined commands, infix commands, and `X?` inferred parameters.
  - **Collections, Mappings, and Indexing** (`collections_and_mappings.mlg`) — Tuples, sets, set builders, function literals, mapping sugar, named calls, indexing, and variadic slices/builtins.
  - **Builtins and Coercions** (`builtins_and_coercions.mlg`) — Builtin types (`\\...`), builtin clause commands, and `\type@value` coercions.
  - **Command and Entity Headings** (`command_headings.mlg`) — Ordinary, optional, infix, spec-infix, refined, special-operator, variadic (1D/2D), mapping-selector, and entity headings.
  - **Aliases** (`aliases.mlg`) — Expression (`:=>`), writing (`:~>`), and specification-operator (`:->`, `:<->:`) aliases.
- **Definitions, Refinements, and Relations** (`definitions/`)
  - **`Declares:`** (`declares.mlg`) — Nominal types, tuple metadata, `extends:`, and infix specifications.
  - **`Defines:` and `Realizes:`** (`defines.mlg`) — Concrete values, `abstractly:` definitions, and realizations.
  - **`Refines:`** (`refines.mlg`) — Adjectives, exact-base `specifies:`, dynamic subtype adaptation, tuple component refinement, `implicitly:`, and `explicitly:`.
  - **States, Disambiguates, Relations, and Topics** (`states_and_relations.mlg`) — `States:`, `Disambiguates:`, `Relation:`, `Equivalent:`, and `Topic:`.
  - **Support Sections, `Requires:`, and `Enables:`** (`support_sections.mlg`) — `using:`, `when:`, `assuming:`, `specifies:`, `expresses:`, `satisfies:`, capabilities, `from:`, and `view:`.
  - **`Specify:` and Numeric Literals** (`specify_and_literals.mlg`) — `decimal:`, `zeroOrPositiveInt:`, `positiveInt:`, and `int:`.
- **Propositions, Clauses, and Proofs** (`propositions/`)
  - **Theorems, Axioms, Conjectures, and Examples** (`theorems_axioms_conjectures.mlg`) — Propositions, `Proof:` scoping, and `Example:`.
  - **Quantifiers and Local Bindings** (`quantifiers_and_bindings.mlg`) — `forAll:`, `exists:`, `existsUnique:`, and `let:`.
  - **Logical Connectives, Conditionals, and Statements** (`logical_clauses.mlg`) — `allOf:`, `anyOf:`, `oneOf:`, `equivalently:`, `not:`, `if:`/`then:`, `iff:`, `piecewise:`, and statement vs. binding positions.
  - **Assertions and Justifications** (`have_and_justification.mlg`) — `have:`/`iff:`, `have:`/`asserting:`/`by:`/`because:`, and `Appendix:` `. justification:`.
- **Appendix, Prose, and Rendering** (`documentation/`)
  - **Prose, Writing, People, and Resources** (`prose_and_entities.mlg`) — Prose headings, `Writing:`, `Person:`, and `Resource:` fields.
  - **`Appendix:` and Metadata** (`appendix.mlg`) — Unordered rules, documented entries, containers, per-construct matrix, and `metadata:`.
  - **Templates and Rendering** (`templates_and_rendering.mlg`) — `written:`/`called:`/`adjective:`, `A?`/`A+?`/`A-?`, `@[...]{...}`, variadic placeholders, card layout, and KaTeX checks.
  - **Mathlingua in Prose** (`embedded_prose.mlg`) — `{. ... .}`, `{{. ... .}}`, `{: \thm :}`, quotations, `<<scope>>` markers, and code fences.
- **Type Checking and Resolution** (`type_checking/`)
  - **Type System and Unification** (`type_system.mlg`) — Fact tracking, subtyping, refinements, set-builder membership, unification, and implicit assertions.
  - **Operator, Capability, and View Resolution** (`resolution.mlg`) — Plain vs. colon-directed operators, `Disambiguates:`, capabilities, coercions, views, `Specify:`, and overloads.
  - **What Is Checked and What Is Not** (`diagnostics_and_scope.mlg`) — Complete checking guarantees and intentional boundaries.
- **The `mlg` Tool** (`cli/`)
  - **Setup, Global Options, and Basic Commands** (`installation_and_workflow.mlg`) — Installation, event filters, `init`, `clean`, and `version`.
  - **Checking and Formatting** (`checking_and_formatting.mlg`) — `check` and `format`.
  - **Viewing, Exporting, and Releasing** (`viewing_and_exporting.mlg`) — `view`, `export`, and `release`.
  - **Search, Structure, LSP, and Advanced Commands** (`inspection_and_ide.mlg`) — `search`, `structure`, `lsp`, `debug`, `extract`, `report`, and `whte_rbt.obj`.
- **Reference Summary** (`cheatsheet.mlg`) — Single-page quick reference.
