# CLI Interface Specification

This document defines the complete command-line interface for SortSmith, including all commands, arguments, flags, output formats, and exit codes.

## 🚀 Command Overview

SortSmith provides a single binary (`sortsmith`) with multiple subcommands for different operations:

```bash
sortsmith <COMMAND> [OPTIONS] [FILES...]
```

## 📋 Commands

### `check` - Analyze Code Style

**Purpose**: Analyze files for style violations without making changes.

**Syntax**:

```bash
sortsmith check [OPTIONS] [FILES...]
```

**Behavior**:

- Scan specified files or directories for style violations
- Report all found issues with file locations and descriptions
- Exit with code 0 if no issues found, code 1 if issues found

**Examples**:

```bash
# Check a single file
sortsmith check src/lib.rs

# Check all Rust files in src directory
sortsmith check src/

# Check specific files with glob pattern
sortsmith check "src/**/*.rs"

# Check entire project (workspace aware)
sortsmith check
```

### `fix` - Auto-fix Style Issues

**Purpose**: Automatically fix style violations with safety validation.

**Syntax**:

```bash
sortsmith fix [OPTIONS] [FILES...]
```

**Behavior**:

- Create backup of each file before modification
- Apply style fixes automatically
- Validate changes with `cargo check` and `clippy`
- Restore from backup if validation fails
- Report all changes made and any failures

**Safety Protocol**:

1. Create `.sortsmith-backup-{timestamp}` file
2. Apply style fixes to original file
3. Run `cargo check` on modified file
4. Run `clippy` on modified file (if available)
5. If validation passes: remove backup
6. If validation fails: restore from backup, report error

**Examples**:

```bash
# Fix a single file
sortsmith fix src/lib.rs

# Fix all files in directory with dry-run preview
sortsmith fix --dry-run src/

# Fix with custom configuration
sortsmith fix --config .sortsmith-custom.toml src/
```

### `config` - Configuration Management

**Purpose**: Manage SortSmith configuration files and settings.

**Syntax**:

```bash
sortsmith config <SUBCOMMAND> [OPTIONS]
```

**Subcommands**:

#### `config init`

Create a new configuration file in the current directory.

```bash
sortsmith config init [--global] [--template TEMPLATE]
```

**Options**:

- `--global`: Create global user configuration instead of project configuration
- `--template TEMPLATE`: Use predefined template (`strict`, `relaxed`, `minimal`)

#### `config validate`

Validate configuration file syntax and rules.

```bash
sortsmith config validate [CONFIG_FILE]
```

#### `config show`

Display current effective configuration (merged global + project).

```bash
sortsmith config show [--format FORMAT]
```

**Examples**:

```bash
# Create project configuration with strict template
sortsmith config init --template strict

# Validate current configuration
sortsmith config validate

# Show effective configuration as JSON
sortsmith config show --format json
```

### `validate` - Validate Modified Files

**Purpose**: Validate that files compile and pass linting after manual changes.

**Syntax**:

```bash
sortsmith validate [OPTIONS] [FILES...]
```

**Behavior**:

- Run `cargo check` on specified files
- Run `clippy` on specified files (if available)
- Report compilation or lint errors
- Exit with appropriate error code

**Examples**:

```bash
# Validate single file
sortsmith validate src/lib.rs

# Validate entire project
sortsmith validate
```

## 🎛️ Global Options

These options are available for all commands:

### `--config PATH`

**Purpose**: Specify custom configuration file path.
**Default**: Auto-discover `.sortsmith.toml` and global config.
**Example**: `--config .sortsmith-strict.toml`

### `--verbose` / `-v`

**Purpose**: Enable verbose output with detailed processing information.
**Behavior**: Show debug information, processing steps, and timing.
**Example**: `sortsmith check -v src/`

### `--quiet` / `-q`

**Purpose**: Suppress all non-error output.
**Behavior**: Only show error messages, no progress or success messages.
**Example**: `sortsmith fix -q src/`

### `--format FORMAT`

**Purpose**: Specify output format for structured data.
**Options**: `text` (default), `json`, `yaml`
**Example**: `--format json`

### `--color WHEN`

**Purpose**: Control colored output.
**Options**: `always`, `never`, `auto` (default)
**Example**: `--color never`

## 🔧 Command-Specific Options

### Fix Command Options

#### `--dry-run`

**Purpose**: Preview changes without modifying files.
**Behavior**: Show what would be changed, don't create backups or modify files.
**Example**: `sortsmith fix --dry-run src/`

#### `--no-backup`

**Purpose**: Skip backup creation (faster but less safe).
**Behavior**: Apply changes directly without backup files.
**Warning**: Only use when files are under version control.
**Example**: `sortsmith fix --no-backup src/lib.rs`

#### `--no-validate`

**Purpose**: Skip post-modification validation with cargo/clippy.
**Behavior**: Apply fixes without running `cargo check` or `clippy`.
**Warning**: May produce non-compiling code.
**Example**: `sortsmith fix --no-validate src/`

#### `--keep-backups`

**Purpose**: Keep backup files even after successful validation.
**Behavior**: Don't delete `.sortsmith-backup-*` files after successful fixes.
**Example**: `sortsmith fix --keep-backups src/`

### Check Command Options

#### `--summary`

**Purpose**: Show only summary statistics, not individual violations.
**Behavior**: Report counts of issues by category and file.
**Example**: `sortsmith check --summary src/`

#### `--rule-categories CATEGORIES`

**Purpose**: Check only specific rule categories.
**Options**: `imports`, `docs`, `organization`, `all` (default)
**Example**: `--rule-categories imports,docs`

## 📁 File Path Handling

### Path Resolution

**Single Files**: Absolute or relative paths to `.rs` files.

```bash
sortsmith check src/lib.rs
sortsmith check /absolute/path/to/file.rs
```

**Directories**: Recursively process all `.rs` files in directory.

```bash
sortsmith check src/          # All .rs files in src/
sortsmith check .             # All .rs files in current directory
```

**Glob Patterns**: Pattern matching for complex file selection.

```bash
sortsmith check "src/**/*.rs"        # Recursive glob
sortsmith check "src/parser_*.rs"    # Pattern matching
sortsmith check "{src,tests}/**/*.rs" # Multiple directories
```

**Workspace Detection**: Automatically detect and respect Cargo workspace structure.

- If no files specified, process entire workspace
- Respect workspace member boundaries
- Skip `target/` directories automatically

### File Filtering

**Automatic Exclusions**:

- Files in `target/` directories
- Files matching `.gitignore` patterns (when processing directories)
- Non-`.rs` files (unless explicitly specified)

**Override Options**:

- `--include-ignored`: Process files normally excluded by `.gitignore`
- `--include-target`: Process files in `target/` directories
- `--extensions EXTS`: Process additional file extensions

## 📊 Output Formats

### Text Format (Default)

**Human-readable output with color coding and clear formatting:**

```
🦀 SortSmith v1.0.0 - Checking 5 files...

❌ src/lib.rs:12:1
   Module organization: Item 'MyStruct' appears in wrong section
   Expected: structs (section 9), Found: before imports (section 2)

❌ src/parser.rs:45:5
   Documentation: Missing documentation for private function 'parse_token'
   Required: All private items must have documentation comments

✅ src/config.rs: All checks passed

⚠️  src/utils.rs: Skipped due to syntax errors

📊 Summary:
   Files processed: 4/5
   Issues found: 2
   Files with issues: 2
   Files skipped: 1
```

### JSON Format

**Structured output for tool integration:**

```json
{
  "version": "1.0.0",
  "summary": {
    "files_processed": 4,
    "files_total": 5,
    "issues_found": 2,
    "files_with_issues": 2,
    "files_skipped": 1
  },
  "results": [
    {
      "file": "src/lib.rs",
      "status": "issues_found",
      "issues": [
        {
          "rule": "module_organization",
          "severity": "error",
          "line": 12,
          "column": 1,
          "message": "Item 'MyStruct' appears in wrong section",
          "expected": "structs (section 9)",
          "found": "before imports (section 2)"
        }
      ]
    },
    {
      "file": "src/config.rs",
      "status": "passed",
      "issues": []
    }
  ]
}
```

## 🚨 Exit Codes

SortSmith uses standard exit codes to indicate different outcomes:

### `0` - Success

**Conditions**:

- `check`: No style violations found
- `fix`: All fixes applied successfully
- `config`: Configuration operations completed successfully
- `validate`: All validations passed

### `1` - Style Issues Found

**Conditions**:

- `check`: Style violations found and reported
- Only used for `check` command when issues exist but no errors occurred

### `2` - Configuration or System Errors

**Conditions**:

- Invalid command-line arguments
- Configuration file parsing errors
- File system permission errors
- Missing required dependencies (`cargo`, `clippy`)

**Examples**:

- Invalid configuration syntax
- Cannot read/write files due to permissions
- Configuration file not found when explicitly specified

### `3` - Auto-fix Validation Failures

**Conditions**:

- `fix`: Post-modification validation failed (cargo check or clippy errors)
- Files were restored from backup due to validation failures

**Examples**:

- Modified code doesn't compile
- Modified code produces new clippy warnings
- Backup restoration failed

### `4` - Internal Errors

**Conditions**:

- Unexpected runtime errors
- Parser failures on valid Rust code
- System resource exhaustion

## 🔌 Integration Examples

### Git Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit
sortsmith check --quiet --format json > /tmp/sortsmith-results.json
if [ $? -eq 1 ]; then
    echo "❌ Style violations found. Run: sortsmith fix"
    exit 1
fi
```

### CI/CD Pipeline

```yaml
# GitHub Actions
- name: Style Check
  run: |
    sortsmith check --format json --quiet
    if [ $? -eq 1 ]; then
      echo "Style violations found"
      exit 1
    fi
```

### IDE Integration

```bash
# VS Code task configuration
sortsmith check --format json src/lib.rs
```

---

This CLI specification provides the complete interface definition for SortSmith, enabling consistent implementation and integration across different environments and use cases.
