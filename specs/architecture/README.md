# Architecture Overview

This section defines **how SortSmith is structured** - the system architecture, component design, and interfaces that enable the required functionality.

## 🏗️ Documents in This Section

### [System Design](system-design.md)

**Comprehensive component architecture and interfaces:**

- Core component breakdown (AST Parser, Rule Engine, Error Reporter, Integration Layer)
- Component interfaces and data flow
- Plugin architecture for extensibility
- Dependency management and integration points
- Performance optimization strategies

## 🎯 Architecture Philosophy

**Modular Design**: Components are loosely coupled with well-defined interfaces, enabling independent development and testing.

**Extensibility**: The architecture supports future enhancements like custom rule sets, IDE plugins, and additional language support.

**Performance-Oriented**: Design choices prioritize fast execution and minimal memory usage for large codebases.

**Integration-Friendly**: Architecture facilitates seamless integration with existing Rust tooling and development workflows.

## 🔧 Key Architectural Decisions

**AST-Based Processing**: Uses Rust's `syn` crate for robust, accurate parsing that handles all Rust syntax constructs.

**Rule Engine Pattern**: Configurable system for defining and executing style rules, supporting both built-in and custom rules.

**Safety-First Auto-fix**: Backup and validation mechanisms are architectural requirements, not optional features.

**Two-Phase Processing**: Separate analysis and modification phases enable dry-run capabilities and safer auto-fixing.

## 🔗 Related Sections

- **[Requirements](../requirements/README.md)** - What the architecture must support
- **[Design](../design/README.md)** - Detailed design specifications for each component
- **[Operations](../operations/README.md)** - How the architecture serves user workflows
