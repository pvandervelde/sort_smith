# SortSmith

A comprehensive code style enforcement tool for Rust projects that goes beyond `clippy` and `rustfmt` to enforce custom organizational and documentation standards.

## 🎯 Purpose

While `clippy` catches common mistakes and `rustfmt` handles formatting, many teams need additional style guidelines that aren't covered by these standard tools. SortSmith fills this gap by providing:

- **Module Organization Enforcement**: Ensures consistent ordering of imports, types, functions, and other items within modules
- **Comprehensive Documentation Validation**: Verifies that all code elements (including private ones) are properly documented
- **Team-Specific Style Rules**: Customizable rules that align with your project's coding standards

## ✨ Key Features

### 📋 Module Organization Checking

Enforces a strict, consistent order for module elements:

1. **Module attributes** (`#![...]`)
2. **Organized imports** with sub-ordering:
   - Standard library imports (`std::`, `core::`, `alloc::`)
   - Third-party crate imports (alphabetical)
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

### 📚 Documentation Enforcement

- Validates that all public and private items have documentation
- Checks for meaningful descriptions, parameter documentation, and corner case explanations
- Integrates with Rust's built-in `missing_docs` lint and clippy's `missing_docs_in_private_items`

### 🔧 Implementation Details

- **Built with `syn` crate**: Leverages Rust's official parsing library for accurate AST analysis
- **Precise error reporting**: Points to exact locations with clear, actionable error messages
- **Fast execution**: Efficient parsing and checking with minimal overhead
- **Integration-friendly**: Works seamlessly with existing CI/CD pipelines

## 🚀 Usage

### Basic Usage

```bash
# Check a single file
style-check src/lib.rs

# Check all Rust files in a project
find src -name "*.rs" -exec style-check {} \;
```

### Integration with Development Workflow

```bash
# Complete style check script
./check-style.sh  # Runs rustfmt, clippy, and style-check together
```

### CI/CD Integration

```yaml
# GitHub Actions example
- name: Style Check
  run: |
    cargo build --bin style-check
    ./check-style.sh
```

## 📊 Example Output

```
🦀 Running Rust style checks...
❌ src/lib.rs: Item 'MyStruct' appears in wrong section order
❌ src/utils.rs: Item 'helper_b' should come before 'helper_z' (alphabetical order)
❌ src/api.rs: Missing documentation for 'private_helper'
✅ src/main.rs: All checks passed
```

## 🛠 Technical Architecture

### Core Components

- **AST Parser**: Uses `syn` with `full` feature for complete Rust syntax support
- **Rule Engine**: Configurable system for defining and checking style rules
- **Error Reporter**: Detailed diagnostic system with file/line information
- **Integration Layer**: Hooks for CI/CD, pre-commit, and IDE integration

### Dependencies

```toml
syn = { version = "2.0", features = ["full", "extra-traits"] }
quote = "1.0"  # For code generation and formatting
```

## 🔄 Workflow Integration

### Pre-commit Hooks

```bash
#!/bin/bash
# .git/hooks/pre-commit
cargo build --bin style-check 2>/dev/null || exit 1
./check-style.sh
```

### IDE Integration

- Can be configured as a custom build task in VS Code, IntelliJ, etc.
- Provides instant feedback during development
- Integrates with existing Rust analyzer setup

### Team Development

- **Consistency**: Ensures all team members follow the same organizational patterns
- **Code Review Efficiency**: Reduces time spent on style discussions during reviews
- **Knowledge Transfer**: Makes codebases more approachable for new team members

## 🎯 Benefits

### For Individual Developers

- **Faster Navigation**: Consistent organization makes finding code elements predictable
- **Reduced Cognitive Load**: Standard patterns reduce mental overhead
- **Better Documentation Habits**: Enforced documentation improves code quality

### For Teams

- **Unified Standards**: Eliminates "bikeshedding" discussions about code organization
- **Improved Maintainability**: Consistent structure makes refactoring and debugging easier
- **Onboarding Acceleration**: New team members can navigate codebases more quickly

### For Projects

- **Professional Quality**: Well-organized, documented code appears more mature and reliable
- **Library Readiness**: Comprehensive documentation makes code suitable for public release
- **Long-term Sustainability**: Clear organization and documentation improve long-term maintainability

## 🔧 Customization

The tool is designed to be configurable for different team preferences:

```rust
// Example: Custom section ordering
const CUSTOM_ORDER: &[ItemType] = &[
    ItemType::Use,
    ItemType::Mod,
    ItemType::Const,
    // ... custom ordering
];
```

## 📈 Roadmap

- **Configuration File Support**: `.style-guard.toml` for project-specific rules
- **IDE Extensions**: Native plugins for popular editors
- **Additional Rule Sets**: Support for different organizational philosophies
- **Performance Optimizations**: Incremental checking for large codebases
- **Integration Templates**: Ready-made CI/CD configurations for popular platforms

---

**SortSmith** transforms code organization from a manual, error-prone process into an automated, consistent practice that scales with your team and project growth.
