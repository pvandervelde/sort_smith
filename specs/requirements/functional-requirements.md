# Functional Requirements

This document defines the core behaviors and capabilities that SortSmith must provide. These requirements are implementation-agnostic and focus on **what** the tool does rather than **how** it does it.

## 🎯 Core Functionality

### Module Organization Enforcement

SortSmith must enforce a strict, consistent order for module elements across all Rust source files:

1. **Module attributes** (`#![...]`)
2. **Organized imports** with sub-ordering:
   - Standard library imports (`std::`, `core::`, `alloc::`)
   - Third-party crate imports (alphabetical order)
   - Current crate imports (`crate::`)
   - Local module imports (`super::`, `self::`)
3. **Module declarations** (`mod` statements)
4. **Re-exports** (`pub use` statements)
5. **Constants and statics**
6. **Type aliases**
7. **Macros**
8. **Traits** (with methods in alphabetical order)
9. **Structs** (each followed by their `impl` blocks)
10. **Enums** (each followed by their `impl` blocks)
11. **External type implementations**
12. **Free functions**
13. **Main function** (always last)

### Documentation Validation

SortSmith must validate documentation completeness and quality:

- **Coverage Requirement**: All public and private items must have documentation comments
- **Quality Standards**: Documentation must include clear explanations of purpose and behavior
- **Parameter Documentation**: Functions must document all parameters, return values, and error conditions
- **Integration**: Must work alongside Rust's built-in `missing_docs` lint and clippy's `missing_docs_in_private_items`

### Auto-fix Capabilities

SortSmith must provide automatic code reorganization with safety mechanisms:

- **Code Reorganization**: Automatically reorder module elements according to style rules
- **Documentation Generation**: Generate placeholder documentation for missing items
- **Safety Protocols**: Create backups and validate changes before finalizing modifications
- **Dry-run Mode**: Preview changes without modifying files

## 🛡️ Safety Requirements

### File Safety Protocol

**Backup Creation**: Before modifying any file, SortSmith must create a backup copy with a unique identifier.

**Validation Pipeline**: After modification, SortSmith must validate the changed file using:

- `cargo check` for compilation validation
- `clippy` for lint validation (when available)

**Automatic Rollback**: If validation fails, SortSmith must automatically restore the original file from backup and report the specific failure reason.

**Backup Cleanup**: After successful validation, SortSmith may remove backup files or provide options for cleanup behavior.

### Processing Safety

**Syntax Error Handling**: Files with syntax errors must be skipped with a warning message, without stopping overall processing.

**Parse Failure Handling**: Files that cannot be parsed by the `syn` crate must be ignored with a debug log message.

**Permission Handling**: Files that cannot be read or written must be skipped with appropriate error messages.

## 🔧 Configuration Requirements

### Configuration System

**Two-tier Configuration**:

- **Global Configuration**: User-wide defaults stored in `~/.config/sortsmith/config.toml`
- **Project Configuration**: Project-specific overrides in `.sortsmith.toml` in the project root

**Configuration Inheritance**: Project configuration must override global configuration with clear precedence rules.

**Rule Categories**: Configuration must support enabling/disabling entire categories of rules:

- Module organization rules
- Documentation enforcement rules
- Import sorting rules
- Alphabetical ordering rules

### Configuration Validation

**Schema Validation**: Configuration files must be validated against a defined schema with clear error messages for invalid configurations.

**Rule Conflict Detection**: When rule conflicts are detected, SortSmith must display specific conflict details and exit with an error code.

**Default Behavior**: Missing configuration files must use documented default values without generating errors.

## 📊 Error Handling Requirements

### Processing Errors

**Syntax Errors**:

- Behavior: Skip file, continue processing other files
- Output: Warning message with file path and error details
- Exit Code: Continue with normal exit code if other files process successfully

**Rule Conflicts**:

- Behavior: Stop processing, display conflict details
- Output: Specific description of conflicting rules and affected files
- Exit Code: Non-zero exit code indicating configuration error

**Parse Failures**:

- Behavior: Ignore file, continue processing
- Output: Debug log message (not user-visible by default)
- Exit Code: Continue with normal exit code

**Permission Errors**:

- Behavior: Skip file, continue processing
- Output: Warning message with file path and permission issue
- Exit Code: Continue with normal exit code

### Validation Errors

**Compilation Failures**: When `cargo check` fails after auto-fix:

- Restore original file from backup
- Report specific compilation error
- Exit with non-zero code indicating auto-fix failure

**Lint Failures**: When `clippy` reports new issues after auto-fix:

- Restore original file from backup
- Report clippy warnings/errors
- Exit with non-zero code indicating auto-fix failure

## 📁 File Processing Requirements

### Input Handling

**File Discovery**: SortSmith must support:

- Individual file paths (`sortsmith src/lib.rs`)
- Directory scanning (`sortsmith src/`)
- Glob patterns (`sortsmith "src/**/*.rs"`)
- Workspace detection and processing

**File Filtering**: SortSmith must:

- Process only `.rs` files by default
- Skip files in `target/` directories
- Respect `.gitignore` patterns when processing directories
- Allow explicit file inclusion overriding filters

### Output Requirements

**Progress Reporting**: For multi-file operations, SortSmith must provide progress feedback.

**Results Summary**: After processing, SortSmith must report:

- Number of files processed
- Number of files with issues found
- Number of files successfully auto-fixed
- Number of files skipped due to errors

**Detailed Reporting**: SortSmith must provide detailed information about:

- Specific rule violations found
- Exact file locations (file path, line number)
- Description of required changes
- Reasons for any skipped files

## 🚀 Performance Requirements

### Processing Speed

**Small Files** (< 1KB): Process in under 10ms per file
**Medium Files** (1KB - 100KB): Process in under 100ms per file
**Large Files** (> 100KB): Process in under 1 second per file

### Memory Usage

**Base Memory**: SortSmith must use less than 50MB of memory for startup and basic operations
**Per-File Memory**: Additional memory usage must not exceed 5MB per file being processed
**Concurrent Processing**: When processing multiple files, memory usage must scale linearly, not exponentially

### Scalability

**Large Codebases**: Must efficiently process projects with 1000+ Rust files
**Incremental Processing**: Must support incremental processing of changed files only
**Parallel Processing**: Should support concurrent processing of independent files when beneficial

## 🔌 Integration Requirements

### Tool Compatibility

**Cargo Integration**: Must work correctly in Cargo workspaces and projects
**Rustfmt Compatibility**: Must not conflict with `rustfmt` formatting
**Clippy Integration**: Must integrate with `clippy` for validation without conflicts
**IDE Support**: Must provide structured output suitable for IDE integration

### Workflow Integration

**Exit Codes**: Must provide meaningful exit codes for different scenarios:

- 0: Success, no issues found
- 1: Issues found and reported (check mode)
- 2: Configuration or system errors
- 3: Auto-fix failures (validation errors)

**Output Formats**: Must support multiple output formats:

- Human-readable text (default)
- JSON structured output (for tool integration)
- Quiet mode (minimal output)
- Verbose mode (detailed debugging information)

---

These functional requirements define the complete scope of SortSmith's behavior and serve as the foundation for implementation, testing, and validation.
