# Rule Specifications

This document provides precise definitions of all style rules and enforcement algorithms that SortSmith implements. Each rule includes exact behavior, edge case handling, and conflict resolution procedures.

## 📋 Module Organization Rules

### Element Ordering Algorithm

SortSmith enforces a strict 13-element ordering within each Rust module. Items must appear in this exact sequence:

#### 1. Module Attributes (`#![...]`)

**Definition**: Inner attributes that apply to the entire module.

**Examples**:

```rust
#![allow(dead_code)]
#![warn(missing_docs)]
#![cfg_attr(feature = "serde", derive(Serialize))]
```

**Edge Cases**:

- Multiple module attributes: maintain source order
- Conditional attributes (`#[cfg(...)]`): treated as module attributes
- Mixed inner/outer attributes: inner attributes stay at top, outer attributes move with their items

#### 2. Import Statements (`use`)

**Definition**: All `use` statements, organized by import source with sub-ordering.

**Sub-ordering Algorithm**:

1. **Standard Library Imports** (`std::`, `core::`, `alloc::`):
   - Alphabetical by full path
   - `std::` before `core::` before `alloc::`

2. **Third-party Crate Imports**:
   - Alphabetical by crate name
   - Within each crate, alphabetical by full path

3. **Current Crate Imports** (`crate::`):
   - Alphabetical by path after `crate::`

4. **Local Module Imports** (`super::`, `self::`):
   - `super::` before `self::`
   - Alphabetical within each category

**Import Grouping**:

- Blank line between each major category
- No blank lines within categories
- Preserve glob imports (`use std::*;`) but sort them within their category

**Examples**:

```rust
// Standard library
use std::collections::HashMap;
use std::fs::File;

// Third-party
use serde::{Deserialize, Serialize};
use tokio::runtime::Runtime;

// Current crate
use crate::config::Config;
use crate::parser::Parser;

// Local modules
use super::utils;
use self::helpers::format_output;
```

#### 3. Module Declarations (`mod`)

**Definition**: Module declaration statements.

**Ordering**: Alphabetical by module name.

**Examples**:

```rust
mod config;
mod parser;
mod utils;
```

#### 4. Re-exports (`pub use`)

**Definition**: Public re-export statements.

**Ordering**: Follow same algorithm as import statements, but maintain `pub use` syntax.

**Examples**:

```rust
pub use std::collections::HashMap;
pub use crate::config::Config;
```

#### 5. Constants and Statics

**Definition**: `const` and `static` declarations.

**Ordering**:

- All `const` declarations first, alphabetical by name
- All `static` declarations second, alphabetical by name

**Examples**:

```rust
const DEFAULT_BUFFER_SIZE: usize = 8192;
const MAX_CONNECTIONS: u32 = 100;

static GLOBAL_CONFIG: Lazy<Config> = Lazy::new(|| Config::default());
```

#### 6. Type Aliases

**Definition**: `type` alias declarations.

**Ordering**: Alphabetical by alias name.

**Examples**:

```rust
type Result<T> = std::result::Result<T, Error>;
type UserId = u64;
```

#### 7. Macros

**Definition**: Macro definitions using `macro_rules!`.

**Ordering**: Alphabetical by macro name.

**Examples**:

```rust
macro_rules! debug_print {
    ($($arg:tt)*) => { println!("[DEBUG] {}", format!($($arg)*)); };
}

macro_rules! error_bail {
    ($msg:expr) => { return Err($msg.into()); };
}
```

#### 8. Traits

**Definition**: Trait definitions with their methods.

**Ordering**:

- Alphabetical by trait name
- Within each trait, methods alphabetical by name
- Associated types before associated constants before methods

**Examples**:

```rust
trait Configurable {
    type Config;

    const DEFAULT_ENABLED: bool = true;

    fn configure(&mut self, config: Self::Config);
    fn is_enabled(&self) -> bool;
}

trait Parseable {
    fn parse(input: &str) -> Result<Self, ParseError>;
}
```

#### 9. Structs (with their `impl` blocks)

**Definition**: Struct definitions immediately followed by their implementation blocks.

**Ordering**:

- Alphabetical by struct name
- Each struct immediately followed by all its `impl` blocks
- Multiple `impl` blocks ordered: inherent implementations first, then trait implementations alphabetically by trait name

**Examples**:

```rust
struct Config {
    enabled: bool,
    timeout: Duration,
}

impl Config {
    fn new() -> Self {
        Self {
            enabled: true,
            timeout: Duration::from_secs(30),
        }
    }
}

impl Default for Config {
    fn default() -> Self {
        Self::new()
    }
}

struct Parser {
    buffer: String,
}

impl Parser {
    fn parse(&self, input: &str) -> Result<Token, ParseError> {
        // implementation
    }
}
```

#### 10. Enums (with their `impl` blocks)

**Definition**: Enum definitions immediately followed by their implementation blocks.

**Ordering**: Same as structs - alphabetical by enum name, with immediate `impl` blocks.

**Examples**:

```rust
enum ParseError {
    InvalidSyntax(String),
    UnexpectedToken(Token),
}

impl ParseError {
    fn message(&self) -> &str {
        match self {
            ParseError::InvalidSyntax(s) => s,
            ParseError::UnexpectedToken(_) => "Unexpected token",
        }
    }
}

impl Display for ParseError {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.message())
    }
}
```

#### 11. External Type Implementations

**Definition**: `impl` blocks for types defined in other modules or crates.

**Ordering**: Alphabetical by target type name.

**Examples**:

```rust
impl Display for Config {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        write!(f, "Config(enabled: {})", self.enabled)
    }
}

impl From<String> for ParseError {
    fn from(s: String) -> Self {
        ParseError::InvalidSyntax(s)
    }
}
```

#### 12. Free Functions

**Definition**: Standalone function definitions not associated with any type.

**Ordering**: Alphabetical by function name.

**Examples**:

```rust
fn format_duration(duration: Duration) -> String {
    format!("{}ms", duration.as_millis())
}

fn parse_config_file(path: &Path) -> Result<Config, ConfigError> {
    // implementation
}
```

#### 13. Main Function

**Definition**: The `main` function, if present.

**Ordering**: Always last, regardless of name.

**Examples**:

```rust
fn main() {
    let config = Config::default();
    run_application(config);
}
```

## 🔤 Alphabetical Sorting Specifications

### Case Sensitivity

**Rule**: Case-insensitive alphabetical sorting using ASCII comparison.

**Algorithm**:

1. Convert identifiers to lowercase for comparison
2. Compare using standard ASCII byte ordering
3. If lowercase versions are equal, prefer lowercase version first

**Examples**:

```rust
// Correct ordering:
const API_KEY: &str = "key";
const api_version: u32 = 1;
const Database: &str = "db";
```

### Special Characters

**Rule**: Underscore (`_`) sorts before alphabetic characters.

**Algorithm**:

1. `_` characters sort before `a-z`
2. Numbers sort before `_`
3. Other special characters follow ASCII ordering

**Examples**:

```rust
// Correct ordering:
const _INTERNAL: i32 = 1;
const API_KEY: &str = "key";
const database_url: &str = "url";
```

### Multi-part Identifiers

**Rule**: Sort by full identifier, not individual parts.

**Examples**:

```rust
// Correct ordering:
use std::collections::HashMap;
use std::collections::hash_map::Entry;
use std::fs::File;
```

## 📚 Documentation Validation Rules

### Coverage Requirements

**Public Items**: Must have documentation comments (`///` or `/** */`).

**Private Items**: Must have documentation comments when `enforce_private_docs` is enabled.

**Required Elements**:

- Purpose: What the item does
- Parameters: Description of each parameter (for functions)
- Returns: Description of return value (for functions)
- Errors: Description of error conditions (for fallible functions)
- Examples: Usage examples for public APIs

### Quality Assessment Algorithm

**Minimum Length**: Documentation must be at least 10 characters after stripping whitespace and comment markers.

**Content Requirements**:

- Must not be placeholder text ("TODO", "FIXME", "...")
- Must contain at least one complete sentence (ending with punctuation)
- Must describe the item's purpose or behavior

**Parameter Documentation**:

- Functions with parameters must document each parameter
- Format: `# Parameters` or inline parameter documentation
- Each parameter must have a description

**Examples**:

```rust
/// Parses a configuration file from the given path.
///
/// # Parameters
/// - `path`: The filesystem path to the configuration file
/// - `strict`: Whether to fail on unknown configuration keys
///
/// # Returns
/// A `Config` instance if parsing succeeds, or a `ConfigError` if parsing fails.
///
/// # Errors
/// Returns `ConfigError::FileNotFound` if the file doesn't exist.
/// Returns `ConfigError::ParseError` if the file contains invalid syntax.
///
/// # Examples
/// ```
/// let config = parse_config_file(&Path::new("config.toml"), true)?;
/// ```
fn parse_config_file(path: &Path, strict: bool) -> Result<Config, ConfigError> {
    // implementation
}
```

## ⚖️ Conflict Resolution

### Rule Priority System

When rules conflict, SortSmith applies this priority order:

1. **Safety Rules**: Never produce invalid Rust syntax
2. **Compilation Rules**: Maintain compilation order dependencies
3. **Ordering Rules**: Apply module organization ordering
4. **Style Rules**: Apply documentation and formatting rules

### Conflict Detection

**Import Dependencies**: Detect when reordering imports would break compilation due to macro dependencies.

**Trait Dependencies**: Detect when moving trait implementations would break compilation.

**Macro Dependencies**: Detect when macro definitions must precede their usage.

### Resolution Strategies

**Dependency Preservation**: When conflicts detected, preserve existing order for conflicting items and report the conflict.

**Partial Application**: Apply rules to non-conflicting items and report which items were skipped.

**User Guidance**: Provide specific guidance on resolving detected conflicts.

## 🚨 Edge Case Handling

### Conditional Compilation

**`#[cfg(...)]` Attributes**: Treat items with conditional compilation as separate entities for sorting.

**Feature Gates**: Maintain feature gate ordering when sorting items.

### Macro-generated Code

**Declarative Macros**: Sort macro invocations that generate items according to the generated item type.

**Procedural Macros**: Treat proc macro attributes as part of the item they decorate.

### Complex Import Patterns

**Glob Imports**: Sort `use module::*` imports within their category but after specific imports from the same module.

**Aliased Imports**: Sort by the alias name, not the original name (`use original as alias`).

**Multi-path Imports**: Sort by the base path, then by the specific imports within braces.

---

These rule specifications provide the algorithmic foundation for SortSmith's code organization enforcement, ensuring consistent and predictable behavior across all Rust codebases.
