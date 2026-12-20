# Configuration System Specification

This document defines the complete configuration system for SortSmith, including file formats, inheritance behavior, validation rules, and configuration management.

## 🏗️ Configuration Architecture

### Two-Tier Configuration System

SortSmith uses a hierarchical configuration system with two levels:

1. **Global Configuration**: User-wide defaults
2. **Project Configuration**: Project-specific overrides

### Configuration Precedence

Configuration values are resolved in this order (highest precedence first):

1. Command-line arguments (`--config`, `--rule-categories`)
2. Project configuration file (`.sortsmith.toml`)
3. Global configuration file (`~/.config/sortsmith/config.toml`)
4. Built-in defaults

## 📁 Configuration File Locations

### Global Configuration

**Path**: `~/.config/sortsmith/config.toml`

**Platform-specific Locations**:

- **Linux/macOS**: `~/.config/sortsmith/config.toml`
- **Windows**: `%APPDATA%\sortsmith\config.toml`

**Purpose**: User-wide default preferences that apply to all projects.

**Creation**:

- Created by `sortsmith config init --global`
- Optional - SortSmith works without global configuration

### Project Configuration

**Path**: `.sortsmith.toml` (in project root)

**Discovery Algorithm**:

1. Look for `.sortsmith.toml` in current directory
2. If not found, search parent directories up to filesystem root
3. Stop at first Cargo workspace root (directory containing `Cargo.toml`)
4. If no project config found, use only global config + defaults

**Purpose**: Project-specific rule customization and team standards.

**Creation**:

- Created by `sortsmith config init` (without `--global`)
- Recommended for team projects to ensure consistent standards

## 📄 Configuration File Format

### TOML Schema

SortSmith configuration files use TOML format with the following structure:

```toml
# SortSmith Configuration File
# Format version for compatibility tracking
version = "1.0"

[rules]
# Rule category enable/disable
module_organization = true
documentation = true
imports = true
alphabetical = true

[rules.module_organization]
# Module organization specific settings
enforce_strict_order = true
allow_custom_sections = false

[rules.documentation]
# Documentation validation settings
require_public_docs = true
require_private_docs = false
min_doc_length = 10
require_examples = false

[rules.imports]
# Import sorting settings
group_by_source = true
sort_within_groups = true
preserve_blank_lines = false

[rules.alphabetical]
# Alphabetical sorting settings
case_sensitive = false
locale_aware = false

[auto_fix]
# Auto-fix behavior settings
create_backups = true
validate_with_cargo = true
validate_with_clippy = true
keep_backups = false

[output]
# Output formatting preferences
color = "auto"        # "always", "never", "auto"
format = "text"       # "text", "json", "yaml"
verbose = false
show_progress = true

[performance]
# Performance tuning options
parallel_processing = true
max_parallel_files = 0  # 0 = auto-detect based on CPU cores
incremental_mode = true
```

### Configuration Schema Validation

**Required Fields**: None - all fields are optional with sensible defaults.

**Field Types**:

- `version`: String (semantic version format)
- `rules.*`: Boolean (enable/disable rule categories)
- `auto_fix.*`: Boolean (auto-fix behavior toggles)
- `output.color`: String enum (`"always"`, `"never"`, `"auto"`)
- `output.format`: String enum (`"text"`, `"json"`, `"yaml"`)
- `performance.max_parallel_files`: Integer (0 = auto-detect)

**Validation Rules**:

- Unknown fields generate warnings but don't cause failures
- Invalid enum values cause configuration errors
- Invalid types (string where boolean expected) cause configuration errors
- Version mismatches generate warnings about potential incompatibility

## ⚙️ Rule Categories

### Module Organization Rules (`rules.module_organization`)

**Purpose**: Control enforcement of the 13-element module ordering.

**Sub-settings**:

```toml
[rules.module_organization]
enabled = true                    # Enable/disable entire category
enforce_strict_order = true       # Require exact 13-element order
allow_custom_sections = false     # Allow user-defined section ordering
preserve_existing_order = false   # Only fix obvious violations
```

**Behavior**:

- `enabled = false`: Skip all module organization checks
- `enforce_strict_order = false`: Allow some flexibility in ordering
- `allow_custom_sections = true`: Respect custom section markers in comments

### Documentation Rules (`rules.documentation`)

**Purpose**: Control documentation validation and enforcement.

**Sub-settings**:

```toml
[rules.documentation]
enabled = true                    # Enable/disable entire category
require_public_docs = true        # Enforce docs for public items
require_private_docs = false      # Enforce docs for private items
min_doc_length = 10              # Minimum meaningful doc length
require_examples = false         # Require usage examples
require_error_docs = true        # Document error conditions
```

**Behavior**:

- `require_private_docs = true`: Enforce documentation for all items
- `min_doc_length = 0`: Accept any non-empty documentation
- `require_examples = true`: Public functions must include usage examples

### Import Sorting Rules (`rules.imports`)

**Purpose**: Control import statement organization and sorting.

**Sub-settings**:

```toml
[rules.imports]
enabled = true                    # Enable/disable entire category
group_by_source = true           # Group std/external/crate/local imports
sort_within_groups = true        # Alphabetical sort within each group
preserve_blank_lines = false     # Keep existing blank line patterns
merge_similar_imports = true     # Combine compatible import statements
```

**Behavior**:

- `group_by_source = false`: Don't separate import categories
- `preserve_blank_lines = true`: Maintain user's blank line formatting
- `merge_similar_imports = false`: Keep all import statements separate

### Alphabetical Sorting Rules (`rules.alphabetical`)

**Purpose**: Control alphabetical ordering behavior across all contexts.

**Sub-settings**:

```toml
[rules.alphabetical]
enabled = true                    # Enable/disable entire category
case_sensitive = false           # Case-insensitive sorting (default)
locale_aware = false             # Use system locale for sorting
underscore_placement = "first"   # "first", "last", "natural"
```

**Behavior**:

- `case_sensitive = true`: Uppercase letters sort before lowercase
- `locale_aware = true`: Use Unicode collation rules
- `underscore_placement = "last"`: Sort `_` after alphabetic characters

## 🔧 Auto-fix Configuration

### Safety Settings (`auto_fix`)

**Purpose**: Control auto-fix behavior and safety mechanisms.

**Settings**:

```toml
[auto_fix]
enabled = true                    # Enable auto-fix capability
create_backups = true            # Create backup files before modification
validate_with_cargo = true      # Run `cargo check` after fixes
validate_with_clippy = true     # Run `clippy` after fixes (if available)
keep_backups = false            # Preserve backup files after success
backup_extension = ".sortsmith-backup"  # Backup file suffix
max_backup_age_days = 7         # Auto-cleanup old backups
```

**Safety Behaviors**:

- `create_backups = false`: Skip backup creation (only with explicit confirmation)
- `validate_with_cargo = false`: Skip compilation validation (dangerous)
- `keep_backups = true`: Never auto-delete backup files

## 📊 Output Configuration

### Display Settings (`output`)

**Purpose**: Control output formatting and verbosity.

**Settings**:

```toml
[output]
format = "text"                  # Output format: "text", "json", "yaml"
color = "auto"                  # Color usage: "always", "never", "auto"
verbose = false                 # Detailed processing information
quiet = false                   # Suppress non-error output
show_progress = true            # Progress bars for multi-file operations
max_line_length = 120          # Line length for text output formatting
```

**Format Behaviors**:

- `format = "json"`: Structured output for tool integration
- `color = "never"`: Plain text output suitable for logging
- `verbose = true`: Include timing, debug info, processing details

## 🚀 Performance Configuration

### Processing Settings (`performance`)

**Purpose**: Control performance optimization and resource usage.

**Settings**:

```toml
[performance]
parallel_processing = true       # Process multiple files concurrently
max_parallel_files = 0          # Max concurrent files (0 = auto-detect)
incremental_mode = true         # Skip unchanged files when possible
cache_parse_results = true      # Cache AST parsing for unchanged files
max_cache_size_mb = 100        # Maximum cache size in megabytes
```

**Performance Behaviors**:

- `parallel_processing = false`: Sequential processing only
- `max_parallel_files = 1`: Limit concurrency for resource-constrained environments
- `incremental_mode = false`: Always reprocess all files

## 🔄 Configuration Management

### Configuration Commands

#### Initialize Configuration

```toml
# Create project configuration
sortsmith config init

# Create global configuration
sortsmith config init --global

# Use template
sortsmith config init --template strict
```

**Templates Available**:

- `strict`: Maximum enforcement, all rules enabled
- `relaxed`: Flexible enforcement, some rules disabled
- `minimal`: Core organization only, documentation optional

#### Validate Configuration

```bash
# Validate current configuration
sortsmith config validate

# Validate specific file
sortsmith config validate .sortsmith-custom.toml
```

**Validation Checks**:

- TOML syntax validation
- Schema compliance verification
- Enum value validation
- Type checking for all fields
- Warning for unknown fields

#### Show Effective Configuration

```bash
# Display merged configuration
sortsmith config show

# Show in different format
sortsmith config show --format json
```

**Output**: Displays the final configuration after merging global, project, and default values.

## 🔗 Configuration Inheritance

### Merge Behavior

When multiple configuration sources exist, SortSmith merges them using these rules:

1. **Replace Primitives**: Boolean, string, and numeric values are replaced entirely
2. **Merge Objects**: Configuration sections are merged recursively
3. **Array Handling**: Arrays replace entirely (no merging of individual elements)

### Example Inheritance

**Global Configuration** (`~/.config/sortsmith/config.toml`):

```toml
[rules]
module_organization = true
documentation = false

[auto_fix]
create_backups = true
validate_with_cargo = true
```

**Project Configuration** (`.sortsmith.toml`):

```toml
[rules]
documentation = true  # Override global setting

[output]
verbose = true       # Add project-specific setting
```

**Effective Configuration**:

```toml
[rules]
module_organization = true    # From global
documentation = true          # From project (overrides global)

[auto_fix]
create_backups = true        # From global
validate_with_cargo = true   # From global

[output]
verbose = true              # From project
# All other output settings use defaults
```

## 🚨 Error Handling

### Configuration Errors

**File Not Found**: When explicitly specified config file doesn't exist, generate error.

**Parse Errors**: Invalid TOML syntax generates specific error with line numbers.

**Schema Violations**: Invalid field types or enum values generate descriptive errors.

**Permission Errors**: Inability to read config files generates warnings, continues with defaults.

### Validation Reporting

```bash
❌ Configuration Error in .sortsmith.toml:12:5
   Invalid value for 'rules.module_organization'
   Expected: boolean (true/false)
   Found: string ("yes")

⚠️  Unknown configuration field 'rules.custom_rule' ignored

✅ Configuration validation passed
```

---

This configuration system provides flexible, hierarchical control over SortSmith's behavior while maintaining simplicity and clear precedence rules for team collaboration and individual customization.
