# Operations Overview

This section defines **how to use and integrate SortSmith** - the complete user interface, integration patterns, and workflow specifications that enable effective adoption.

## ⚙️ Documents in This Section

### [CLI Interface](cli-interface.md)

**Complete command-line interface specification:**

- All commands (`check`, `fix`, `config`, `validate`)
- Command-line arguments and flags (`--dry-run`, `--backup`, `--config-path`)
- Exit codes for different scenarios and error conditions
- Output formats (human-readable, JSON, structured logging)
- File path handling and glob pattern support

### [Workflow Integration](workflow-integration.md)

**Integration with development tools and processes:**

- IDE and editor plugin specifications
- Pre-commit hook templates and configuration
- Build system integration patterns
- Continuous integration setup and examples
- Git workflow integration and automation

## 🎯 Operations Philosophy

**Developer-Centric**: All interfaces and integrations prioritize developer productivity and workflow efficiency.

**Flexible Integration**: Support for diverse development environments, from individual workflows to large team processes.

**Clear Feedback**: Comprehensive, actionable feedback helps users understand and resolve style issues quickly.

**Automation-Ready**: All operations support both interactive use and automated integration without user intervention.

## 🔧 Key Operational Patterns

**Progressive Enhancement**: Basic functionality works immediately, with optional advanced features for power users.

**Safety-First Defaults**: Default behavior prioritizes code safety, with more aggressive options available when explicitly requested.

**Configuration Discovery**: Automatic detection and application of configuration files with clear precedence rules.

**Integration Compatibility**: Seamless operation alongside existing Rust tooling (`rustfmt`, `clippy`, `cargo`) without conflicts.

## 🚀 Usage Scenarios

**Individual Developer**: Quick style checking and auto-fixing during development with instant feedback.

**Team Development**: Consistent enforcement of team style standards with configurable rules and shared configuration.

**Code Review**: Integration with review processes to catch style issues before they enter the main branch.

**Legacy Codebase**: Safe application to existing projects with incremental improvement and validation.

## 🔗 Related Sections

- **[Requirements](../requirements/README.md)** - What operational capabilities are required
- **[Design](../design/README.md)** - How operational features are implemented
- **[Testing](../testing/README.md)** - How operational behavior is validated
