# System Design Specification

This document defines the detailed component architecture, interfaces, and design decisions that implement SortSmith's functionality. It provides the technical foundation for implementation while maintaining the safety and performance requirements.

## 🏗️ High-Level Architecture

### Component Overview

SortSmith follows a modular architecture with clear separation of concerns:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CLI Layer     │    │  Configuration  │    │   Integration   │
│                 │    │    Manager      │    │     Layer       │
│ • Argument      │    │                 │    │                 │
│   parsing       │    │ • Global config │    │ • Cargo        │
│ • Output        │    │ • Project config│    │ • Clippy        │
│   formatting    │    │ • Validation    │    │ • File system  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │  Core Engine    │
                    │                 │
                    │ • File          │
                    │   processor     │
                    │ • Rule engine   │
                    │ • Safety        │
                    │   manager       │
                    └─────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AST Parser    │    │  Rule Executor  │    │ Auto-fix Engine │
│                 │    │                 │    │                 │
│ • Syntax        │    │ • Module org    │    │ • Backup        │
│   analysis      │    │ • Documentation │    │   creation      │
│ • Item          │    │ • Import sort   │    │ • Code          │
│   extraction    │    │ • Validation    │    │   generation    │
│ • Error         │    │                 │    │ • Validation    │
│   handling      │    │                 │    │   pipeline      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Data Flow

1. **Input Processing**: CLI arguments and file paths are parsed and validated
2. **Configuration Loading**: Global and project configurations are discovered and merged
3. **File Discovery**: Target files are identified using path resolution and filtering
4. **AST Parsing**: Each file is parsed into an Abstract Syntax Tree using `syn`
5. **Rule Execution**: Style rules are applied to identify violations and required changes
6. **Auto-fix Application**: Changes are applied with safety protocols (backup, validation)
7. **Result Reporting**: Violations, fixes, and errors are formatted and reported

## 🔧 Core Components

### CLI Layer

**Responsibility**: Command-line interface management and user interaction.

**Key Interfaces**:

```rust
pub struct CliArgs {
    pub command: Command,
    pub files: Vec<PathBuf>,
    pub config_path: Option<PathBuf>,
    pub format: OutputFormat,
    pub verbose: bool,
    pub dry_run: bool,
}

pub enum Command {
    Check,
    Fix { no_backup: bool, no_validate: bool },
    Config(ConfigCommand),
    Validate,
}
```

**Responsibilities**:

- Parse command-line arguments using `clap` or similar
- Validate argument combinations and provide helpful error messages
- Coordinate with other components to execute user commands
- Format and display results to the user

### Configuration Manager

**Responsibility**: Configuration file discovery, parsing, and merging.

**Key Interfaces**:

```rust
pub struct ConfigManager {
    global_config: Option<Config>,
    project_config: Option<Config>,
    effective_config: Config,
}

pub struct Config {
    pub rules: RuleConfig,
    pub auto_fix: AutoFixConfig,
    pub output: OutputConfig,
    pub performance: PerformanceConfig,
}

impl ConfigManager {
    pub fn load() -> Result<Self, ConfigError>;
    pub fn validate(&self) -> Result<(), Vec<ConfigError>>;
    pub fn effective_config(&self) -> &Config;
}
```

**Responsibilities**:

- Discover configuration files using platform-specific paths
- Parse TOML configuration files with detailed error reporting
- Merge global and project configurations with proper precedence
- Validate configuration values against schema requirements

### AST Parser

**Responsibility**: Rust source code parsing and Abstract Syntax Tree management.

**Key Interfaces**:

```rust
pub struct ParsedFile {
    pub path: PathBuf,
    pub ast: syn::File,
    pub items: Vec<ItemInfo>,
}

pub struct ItemInfo {
    pub kind: ItemKind,
    pub name: String,
    pub visibility: Visibility,
    pub attributes: Vec<syn::Attribute>,
    pub span: proc_macro2::Span,
}

pub enum ItemKind {
    ModuleAttribute,
    Use(UseInfo),
    Mod(String),
    Const(String),
    Static(String),
    Type(String),
    Macro(String),
    Trait(TraitInfo),
    Struct(StructInfo),
    Enum(EnumInfo),
    Impl(ImplInfo),
    Function(FunctionInfo),
    Main,
}
```

**Responsibilities**:

- Parse Rust source files using the `syn` crate with full feature support
- Extract and categorize module items according to the 13-element taxonomy
- Handle parsing errors gracefully with detailed error reporting
- Preserve source location information for accurate error reporting

### Rule Engine

**Responsibility**: Style rule definition, execution, and violation detection.

**Key Interfaces**:

```rust
pub trait Rule {
    fn name(&self) -> &str;
    fn category(&self) -> RuleCategory;
    fn check(&self, file: &ParsedFile, config: &Config) -> Vec<Violation>;
}

pub struct Violation {
    pub rule: String,
    pub severity: Severity,
    pub location: Location,
    pub message: String,
    pub suggestion: Option<String>,
}

pub enum RuleCategory {
    ModuleOrganization,
    Documentation,
    Imports,
    Alphabetical,
}
```

**Built-in Rules**:

- **Module Organization Rules**: Enforce 13-element ordering
- **Import Sorting Rules**: Organize imports by source with sub-ordering
- **Documentation Rules**: Validate documentation completeness and quality
- **Alphabetical Rules**: Sort items within categories alphabetically

**Responsibilities**:

- Execute enabled rules against parsed files
- Collect and categorize violations with detailed location information
- Support rule enabling/disabling based on configuration
- Provide clear, actionable violation messages

### Auto-fix Engine

**Responsibility**: Safe automatic code modification with validation.

**Key Interfaces**:

```rust
pub struct AutoFixEngine {
    config: AutoFixConfig,
    backup_manager: BackupManager,
    validator: ValidationPipeline,
}

pub struct Fix {
    pub target: FixTarget,
    pub action: FixAction,
    pub safety_level: SafetyLevel,
}

pub enum FixAction {
    Reorder { items: Vec<ItemIndex>, new_order: Vec<usize> },
    AddDocumentation { item: ItemIndex, doc: String },
    ModifyImports { changes: Vec<ImportChange> },
}

impl AutoFixEngine {
    pub fn apply_fixes(&mut self, file: &mut ParsedFile, fixes: Vec<Fix>) -> Result<FixResult, FixError>;
}
```

**Safety Protocol**:

1. **Backup Creation**: Create timestamped backup before any modification
2. **Change Application**: Apply fixes using `quote` crate for code generation
3. **Validation**: Run `cargo check` and `clippy` on modified file
4. **Success Handling**: Remove backup if validation passes
5. **Failure Handling**: Restore from backup if validation fails

**Responsibilities**:

- Create and manage backup files with unique identifiers
- Apply style fixes while preserving code semantics
- Coordinate with external validation tools (`cargo`, `clippy`)
- Handle validation failures with automatic rollback

### Safety Manager

**Responsibility**: Safety protocol enforcement and error recovery.

**Key Interfaces**:

```rust
pub struct SafetyManager {
    backup_dir: PathBuf,
    validation_timeout: Duration,
}

pub struct BackupInfo {
    pub original_path: PathBuf,
    pub backup_path: PathBuf,
    pub timestamp: SystemTime,
    pub checksum: String,
}

impl SafetyManager {
    pub fn create_backup(&self, file_path: &Path) -> Result<BackupInfo, SafetyError>;
    pub fn restore_from_backup(&self, backup_info: &BackupInfo) -> Result<(), SafetyError>;
    pub fn validate_changes(&self, file_path: &Path) -> Result<ValidationResult, SafetyError>;
}
```

**Validation Pipeline**:

- **Syntax Check**: Verify file can be parsed by `syn`
- **Compilation Check**: Run `cargo check` in file's crate context
- **Lint Check**: Run `clippy` if available and enabled
- **Semantic Preservation**: Verify no functional changes (where possible)

**Responsibilities**:

- Enforce backup creation for all file modifications
- Manage backup file lifecycle and cleanup
- Coordinate validation pipeline execution
- Handle validation failures with appropriate recovery

## 🔌 Integration Layer

### Cargo Integration

**Purpose**: Interface with Cargo for workspace detection and validation.

**Key Interfaces**:

```rust
pub struct CargoWorkspace {
    pub root: PathBuf,
    pub members: Vec<PathBuf>,
    pub target_dir: PathBuf,
}

pub struct CargoValidator {
    workspace: CargoWorkspace,
    timeout: Duration,
}

impl CargoValidator {
    pub fn check_file(&self, file_path: &Path) -> Result<CargoCheckResult, CargoError>;
    pub fn workspace_from_path(path: &Path) -> Result<CargoWorkspace, CargoError>;
}
```

**Responsibilities**:

- Detect Cargo workspace boundaries and member crates
- Execute `cargo check` with appropriate working directory and arguments
- Parse `cargo check` output for compilation errors
- Handle workspace-level dependencies and feature flags

### File System Interface

**Purpose**: Safe file system operations with error handling.

**Key Interfaces**:

```rust
pub struct FileManager {
    dry_run: bool,
    backup_enabled: bool,
}

pub struct FileOperation {
    pub path: PathBuf,
    pub operation: Operation,
    pub safety_check: bool,
}

pub enum Operation {
    Read,
    Write { content: String, backup: bool },
    Backup { target: PathBuf },
    Delete,
}

impl FileManager {
    pub fn execute_operation(&self, op: FileOperation) -> Result<OperationResult, FileError>;
    pub fn discover_rust_files(&self, paths: &[PathBuf]) -> Result<Vec<PathBuf>, FileError>;
}
```

**Responsibilities**:

- Handle file reading/writing with appropriate error handling
- Implement glob pattern matching for file discovery
- Respect `.gitignore` patterns when processing directories
- Manage file permissions and access errors gracefully

## 📊 Error Handling Architecture

### Error Hierarchy

```rust
pub enum SortSmithError {
    Config(ConfigError),
    Parse(ParseError),
    Rule(RuleError),
    AutoFix(AutoFixError),
    Safety(SafetyError),
    Integration(IntegrationError),
    FileSystem(FileSystemError),
}

pub struct ErrorContext {
    pub file_path: Option<PathBuf>,
    pub line_number: Option<usize>,
    pub column_number: Option<usize>,
    pub suggestion: Option<String>,
}
```

### Error Recovery Strategies

**Parse Errors**: Skip file, log warning, continue processing other files.

**Rule Conflicts**: Stop processing, display detailed conflict information.

**Auto-fix Failures**: Restore from backup, report specific validation failure.

**File System Errors**: Skip affected files, continue with accessible files.

**Configuration Errors**: Use defaults where possible, warn about invalid settings.

## 🚀 Performance Optimizations

### Parallel Processing

**Strategy**: Process independent files concurrently using thread pool.

**Implementation**:

```rust
pub struct ParallelProcessor {
    thread_pool: ThreadPool,
    max_concurrent: usize,
}

impl ParallelProcessor {
    pub fn process_files(&self, files: Vec<PathBuf>, processor: FileProcessor) -> Vec<ProcessResult>;
}
```

**Constraints**:

- Respect `max_parallel_files` configuration setting
- Ensure thread safety for shared resources (configuration, error reporting)
- Handle inter-file dependencies (rare but possible with macros)

### Incremental Processing

**Strategy**: Skip files that haven't changed since last successful processing.

**Implementation**:

- Maintain metadata cache with file modification times and checksums
- Compare current file state with cached state
- Skip unchanged files unless forced reprocessing requested

### Memory Management

**Strategy**: Process files in batches to limit peak memory usage.

**Implementation**:

- Stream file processing instead of loading all files into memory
- Release AST data after processing each file
- Implement configurable memory limits with graceful degradation

## 🔧 Dependencies and Integration

### Core Dependencies

**`syn`**: Rust syntax parsing with full language support

- Version: 2.0+
- Features: `["full", "extra-traits"]`
- Purpose: AST parsing and manipulation

**`quote`**: Code generation and formatting

- Version: 1.0+
- Purpose: Generate properly formatted Rust code after fixes

**`tokio` (optional)**: Async runtime for I/O operations

- Version: 1.0+
- Purpose: Async file I/O and parallel processing

**`serde`**: Configuration serialization

- Version: 1.0+
- Features: `["derive"]`
- Purpose: TOML configuration parsing

### External Tool Integration

**Cargo**: Compilation validation and workspace detection

- Required for auto-fix validation
- Optional for check-only operations
- Graceful degradation when not available

**Clippy**: Additional lint validation

- Optional enhancement for auto-fix validation
- Skipped gracefully when not available
- Configurable enable/disable

### Platform Compatibility

**Rust Version**: Minimum Supported Rust Version (MSRV) 1.70+

- Required for stable `syn` 2.0 support
- Ensures availability of modern language features

**Operating Systems**:

- Linux: Full support with standard paths
- macOS: Full support with standard paths
- Windows: Full support with Windows-specific configuration paths

**Architectures**:

- x86_64: Primary target with full optimization
- ARM64: Secondary target with basic support

---

This system design provides the technical foundation for implementing SortSmith while maintaining the safety, performance, and usability requirements defined in the specification. The modular architecture enables independent development and testing of components while ensuring robust integration and error handling.
