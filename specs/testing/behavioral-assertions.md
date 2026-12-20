# Behavioral Assertions

This document contains testable, implementation-agnostic assertions that any SortSmith implementation must satisfy. These assertions serve as validation criteria for implementation correctness and form the basis for comprehensive testing.

## 🎯 Module Organization Assertions

### Element Ordering

**MO-001**: Module attributes (`#![...]`) must appear before all other items in a module.

**MO-002**: Import statements (`use`) must appear in the following sub-order:

1. Standard library imports (`std::`, `core::`, `alloc::`)
2. Third-party crate imports (alphabetical)
3. Current crate imports (`crate::`)
4. Local module imports (`super::`, `self::`)

**MO-003**: Within each import category, imports must be sorted alphabetically by full path.

**MO-004**: Blank lines must separate major import categories, with no blank lines within categories.

**MO-005**: Module declarations (`mod`) must appear after imports and be sorted alphabetically.

**MO-006**: Re-exports (`pub use`) must follow the same ordering rules as imports.

**MO-007**: Constants must appear before statics, both sorted alphabetically within their category.

**MO-008**: Type aliases must be sorted alphabetically by alias name.

**MO-009**: Macro definitions must be sorted alphabetically by macro name.

**MO-010**: Traits must be sorted alphabetically, with methods within each trait sorted alphabetically.

**MO-011**: Structs must be sorted alphabetically, with each struct immediately followed by all its `impl` blocks.

**MO-012**: Enums must be sorted alphabetically, with each enum immediately followed by all its `impl` blocks.

**MO-013**: For types with multiple `impl` blocks, inherent implementations must appear before trait implementations.

**MO-014**: External type implementations must be sorted alphabetically by target type name.

**MO-015**: Free functions must be sorted alphabetically by function name.

**MO-016**: The `main` function, if present, must always appear last regardless of alphabetical order.

### Edge Cases

**MO-E001**: Items with `#[cfg(...)]` attributes must be sorted within their conditional compilation context.

**MO-E002**: Macro-generated items must be sorted according to their generated item type.

**MO-E003**: Multiple module attributes must preserve their source order.

**MO-E004**: Glob imports (`use module::*`) must sort within their category after specific imports from the same module.

## 🔒 Auto-fix Safety Assertions

### Backup Protocol

**AS-001**: Before modifying any file, a backup must be created with a unique identifier.

**AS-002**: Backup files must preserve the original file content exactly, including all whitespace and formatting.

**AS-003**: If validation fails, the original file must be restored from backup without data loss.

**AS-004**: After successful validation, backup files may be removed unless `--keep-backups` is specified.

### Validation Pipeline

**AS-005**: After modification, `cargo check` must be run on the modified file to verify compilation.

**AS-006**: If `clippy` is available and enabled, it must be run after `cargo check` passes.

**AS-007**: If either `cargo check` or `clippy` fails, the modification must be reverted and the failure reported.

**AS-008**: Validation must occur in the context of the file's crate/workspace to ensure dependency resolution.

### Safety Guarantees

**AS-009**: Auto-fix operations must never produce syntactically invalid Rust code.

**AS-010**: Auto-fix operations must never break compilation of previously compiling code.

**AS-011**: Auto-fix operations must preserve the semantic meaning of all code constructs.

**AS-012**: If any safety check fails, the operation must abort and provide specific error information.

## 📚 Documentation Validation Assertions

### Coverage Requirements

**DV-001**: When documentation enforcement is enabled, all public items must have documentation comments.

**DV-002**: When private documentation is enabled, all private items must have documentation comments.

**DV-003**: Documentation comments must use the standard Rust format (`///` for outer, `//!` for inner).

**DV-004**: Documentation must contain meaningful content, not placeholder text.

### Quality Standards

**DV-005**: Function documentation must describe the function's purpose clearly.

**DV-006**: Functions with parameters must document each parameter's purpose and type constraints.

**DV-007**: Functions returning values must document what is returned.

**DV-008**: Fallible functions must document possible error conditions.

**DV-009**: Documentation must contain at least one complete sentence ending with appropriate punctuation.

**DV-010**: Documentation length must be at least 10 meaningful characters after stripping whitespace and comment markers.

## ⚙️ Configuration System Assertions

### Configuration Hierarchy

**CS-001**: Global configuration must be loaded from `~/.config/sortsmith/config.toml` if it exists.

**CS-002**: Project configuration must be loaded from `.sortsmith.toml` in the project root if it exists.

**CS-003**: Project configuration must override global configuration for conflicting settings.

**CS-004**: If neither configuration exists, documented default values must be used.

**CS-005**: Configuration files must be validated against the defined schema with clear error messages for violations.

### Rule Categories

**CS-006**: Configuration must support enabling/disabling entire rule categories:

- `module_organization`: All module ordering rules
- `documentation`: All documentation validation rules
- `imports`: All import sorting rules
- `alphabetical`: All alphabetical ordering rules

**CS-007**: Individual rules within categories may be configured if the implementation supports it.

**CS-008**: Invalid configuration options must produce specific error messages identifying the problem.

## 🚨 Error Handling Assertions

### File Processing Errors

**EH-001**: Files with syntax errors must be skipped with a warning message, processing must continue.

**EH-002**: Files that cannot be parsed by `syn` must be ignored with a debug message, processing must continue.

**EH-003**: Files that cannot be read due to permissions must be skipped with an error message, processing must continue.

**EH-004**: Rule conflicts must cause processing to stop with specific conflict details.

### Exit Code Behavior

**EH-005**: Exit code 0 must be returned when no style violations are found (`check`) or all fixes succeed (`fix`).

**EH-006**: Exit code 1 must be returned when style violations are found during `check` operations.

**EH-007**: Exit code 2 must be returned for configuration errors, system errors, or invalid arguments.

**EH-008**: Exit code 3 must be returned when auto-fix validation fails and files are restored from backup.

**EH-009**: Each exit code must be accompanied by appropriate error messages explaining the cause.

## 📊 Performance Assertions

### Processing Speed

**PF-001**: Files under 1KB must be processed in under 10ms each on standard hardware.

**PF-002**: Files between 1KB-100KB must be processed in under 100ms each on standard hardware.

**PF-003**: Files over 100KB must be processed in under 1 second each on standard hardware.

**PF-004**: Progress reporting must be provided for operations processing more than 5 files.

### Memory Usage

**PF-005**: Base memory usage must not exceed 50MB for startup and basic operations.

**PF-006**: Memory usage must scale linearly with file count, not exponentially.

**PF-007**: Peak memory usage during processing must not exceed base + (5MB × files processed).

### Scalability

**PF-008**: Processing must complete successfully for projects with 1000+ Rust files.

**PF-009**: Incremental processing must be supported to avoid re-processing unchanged files.

**PF-010**: Concurrent processing of independent files must be supported when beneficial.

## 🔌 Integration Assertions

### Tool Compatibility

**IT-001**: SortSmith must not interfere with `rustfmt` formatting of code it doesn't modify.

**IT-002**: SortSmith must work correctly alongside `clippy` without producing conflicts.

**IT-003**: SortSmith must respect Cargo workspace boundaries and member separation.

**IT-004**: SortSmith must work correctly with conditional compilation features (`#[cfg(...)]`).

### Output Format Compatibility

**IT-005**: JSON output must be valid JSON parseable by standard JSON parsers.

**IT-006**: Human-readable output must be clear and actionable for developers.

**IT-007**: Output format must be consistent across different platforms (Windows, macOS, Linux).

**IT-008**: Color output must be disabled when outputting to non-terminal devices unless explicitly requested.

## 🧪 Validation Methodology

### Test Implementation

Each assertion in this document must be validated through automated tests that:

1. **Test the Positive Case**: Verify the assertion holds when conditions are met
2. **Test the Negative Case**: Verify appropriate behavior when conditions are not met
3. **Test Edge Cases**: Verify behavior at boundary conditions and unusual inputs
4. **Test Integration**: Verify the assertion holds in realistic project contexts

### Assertion Verification

**Implementation Requirements**:

- All assertions must be testable with concrete examples
- Test cases must be reproducible across different environments
- Assertion failures must provide specific details about what was expected vs. actual behavior
- Performance assertions must be tested with realistic project sizes and complexity

**Validation Criteria**:

- An implementation passes validation only if ALL assertions are satisfied
- Partial compliance is not acceptable for safety-critical assertions (AS-* series)
- Performance assertions may have reasonable tolerance for different hardware configurations
- Documentation and style assertions must be consistently applied across all supported Rust syntax

---

These behavioral assertions provide the definitive validation criteria for any SortSmith implementation, ensuring consistent, safe, and reliable operation across all supported use cases and environments.
