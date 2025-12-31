# Bitcoin Core - AI Assistant Developer Guide

**Last Updated:** December 2025
**Bitcoin Core Version:** 22.99.0 (development)
**Target Audience:** AI assistants working with the Bitcoin Core codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Directory Structure](#directory-structure)
4. [Core Subsystems](#core-subsystems)
5. [Build System](#build-system)
6. [Testing Infrastructure](#testing-infrastructure)
7. [Development Workflows](#development-workflows)
8. [Code Style and Conventions](#code-style-and-conventions)
9. [Key Concepts](#key-concepts)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)
11. [Common Pitfalls](#common-pitfalls)
12. [Useful Commands](#useful-commands)

---

## Project Overview

### What is Bitcoin Core?

Bitcoin Core is the reference implementation of the Bitcoin protocol. It is open-source software that enables the use of Bitcoin as a peer-to-peer digital currency. Bitcoin Core is a full node implementation that:

- Validates and relays transactions and blocks
- Maintains the complete blockchain
- Provides wallet functionality
- Offers JSON-RPC, REST, and ZMQ interfaces
- Includes a Qt-based GUI application

### Key Characteristics

- **Language:** C++17 (no GNU extensions)
- **License:** MIT
- **Repository:** https://github.com/bitcoin/bitcoin
- **Lines of Code:** ~56,000+ in core src/, extensive testing framework
- **Build System:** GNU Autotools (Automake + Autoconf)
- **Supported Platforms:** Linux, Windows, macOS, BSD variants, Android

### Critical Security Note

Bitcoin Core is a **security-critical project** where any mistake can cost people significant amounts of money. This should inform all development decisions:

- Never skip testing
- Be extremely cautious with consensus-critical code
- Validate all inputs at system boundaries
- Follow established patterns for security-sensitive operations

---

## Codebase Architecture

### High-Level Architecture

Bitcoin Core follows a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│         GUI (Qt) / RPC / REST           │
├─────────────────────────────────────────┤
│            Wallet Subsystem             │
├─────────────────────────────────────────┤
│      Validation / Blockchain Logic      │
├─────────────────────────────────────────┤
│     P2P Network / Message Processing    │
├─────────────────────────────────────────┤
│      Consensus (Critical Layer)         │
├─────────────────────────────────────────┤
│    Script Engine / Cryptography         │
├─────────────────────────────────────────┤
│         Storage (LevelDB/BDB)           │
└─────────────────────────────────────────┘
```

### Design Principles

1. **Consensus Isolation:** Consensus-critical code is isolated in `/src/consensus/`
2. **Interface Abstraction:** Internal interfaces defined in `/src/interfaces/` enable process separation
3. **Modular Design:** Clear boundaries between wallet, node, and GUI components
4. **Thread Safety:** Heavy use of mutexes with compile-time thread safety analysis
5. **RAII:** Resource management follows RAII principles

---

## Directory Structure

### Top-Level Directories

```
bitcoin/
├── src/               # Main source code
├── test/              # Testing infrastructure
│   ├── functional/    # Python functional tests (184 tests)
│   ├── fuzz/          # Fuzz testing
│   ├── lint/          # Static analysis and linting
│   └── util/          # Test utilities
├── doc/               # Documentation
├── contrib/           # Contributed tools and scripts
│   ├── devtools/      # Developer utilities
│   ├── guix/          # Reproducible builds
│   ├── seeds/         # DNS seed generation
│   └── verify-commits/ # Commit signature verification
├── depends/           # Dependency management for cross-compilation
├── build-aux/         # Build system auxiliary files
├── build_msvc/        # Visual Studio build files
├── share/             # Shared resources (icons, examples)
└── ci/                # Continuous Integration scripts
```

### Source Directory (`/src/`) Structure

#### Core Components

| Directory | Purpose | Key Files |
|-----------|---------|-----------|
| `consensus/` | **Consensus-critical code** | `consensus.h`, `tx_verify.cpp`, `merkle.cpp` |
| `validation.cpp/h` | Core validation logic | ~234K lines - heart of the system |
| `chain.cpp/h` | Blockchain index structures | Block index, chain state |
| `coins.cpp/h` | UTXO set management | Coin database, cache |
| `txmempool.cpp/h` | Transaction mempool | ~50K lines, fee estimation |

#### Network Layer

| Directory | Purpose |
|-----------|---------|
| `net.cpp/h` | P2P networking core (~114K lines) |
| `net_processing.cpp/h` | Message processing (~238K lines) |
| `netaddress.cpp/h` | Network address handling |
| `addrman.cpp/h` | Peer address manager |
| `protocol.cpp/h` | Network protocol definitions |

#### Wallet Subsystem

| Directory | Purpose |
|-----------|---------|
| `wallet/` | Complete wallet implementation |
| `wallet/wallet.cpp/h` | Main wallet logic (~127K lines) |
| `wallet/rpcwallet.cpp` | Wallet RPC commands (~246K lines) |
| `wallet/scriptpubkeyman.cpp/h` | Key/script management (~83K lines) |
| `wallet/coinselection.cpp/h` | Coin selection algorithms |
| `wallet/bdb.cpp/h` | Berkeley DB backend |
| `wallet/sqlite.cpp/h` | SQLite backend |

#### RPC Subsystem

| Directory | Purpose |
|-----------|---------|
| `rpc/` | JSON-RPC server and commands |
| `rpc/blockchain.cpp` | Blockchain RPCs (~123K lines) |
| `rpc/rawtransaction.cpp` | Raw transaction RPCs (~93K lines) |
| `rpc/server.cpp/h` | RPC server implementation |

#### Script & Cryptography

| Directory | Purpose |
|-----------|---------|
| `script/` | Bitcoin Script interpreter |
| `script/interpreter.cpp/h` | Script execution engine (~88K lines) |
| `script/descriptor.cpp/h` | Output descriptors (~66K lines) |
| `crypto/` | Cryptographic primitives |
| `crypto/sha256*` | SHA256 (with SIMD optimizations) |
| `crypto/ctaes/` | Constant-time AES |

#### Supporting Components

| Directory | Purpose |
|-----------|---------|
| `qt/` | Qt GUI (131 C++/header files) |
| `util/` | Utility functions (system, strings, time, etc.) |
| `policy/` | Transaction/block policy (fees, RBF, etc.) |
| `index/` | Optional indexes (txindex, blockfilter, coinstats) |
| `node/` | Node-level functionality |
| `init/` | Initialization logic for different executables |
| `interfaces/` | Abstract interfaces for separation |
| `ipc/` | Inter-process communication (experimental) |
| `zmq/` | ZMQ notification interface |
| `primitives/` | Basic blockchain primitives (block, transaction) |

#### External Libraries (Subtrees)

| Directory | Purpose | Maintained By |
|-----------|---------|---------------|
| `secp256k1/` | Elliptic curve library | Bitcoin Core |
| `leveldb/` | Key-value store | Google (subtree) |
| `univalue/` | JSON library | Bitcoin Core |
| `minisketch/` | Set reconciliation | Bitcoin Core |
| `crc32c/` | CRC32C checksums | Google (subtree) |

#### Executables

| File | Executable | Purpose |
|------|------------|---------|
| `bitcoind.cpp` | `bitcoind` | Full node daemon |
| `bitcoin-cli.cpp` | `bitcoin-cli` | RPC client |
| `bitcoin-tx.cpp` | `bitcoin-tx` | Transaction tool |
| `bitcoin-util.cpp` | `bitcoin-util` | Utility tool |
| `bitcoin-wallet.cpp` | `bitcoin-wallet` | Wallet management |
| `qt/bitcoin.cpp` | `bitcoin-qt` | GUI application |

---

## Core Subsystems

### 1. Consensus Layer

**Location:** `/src/consensus/`, parts of `validation.cpp`

The consensus layer contains code that must behave identically across all nodes:

- **Block validation rules** - What makes a block valid
- **Transaction validation** - Transaction format and signature validation
- **Merkle tree computation** - Block transaction commitment
- **Proof of work** - Mining difficulty and validation

**Critical:** Changes to consensus code require extensive review and usually a BIP (Bitcoin Improvement Proposal).

### 2. Validation & Blockchain

**Location:** `/src/validation.cpp/h`, `/src/chain.cpp/h`

Core validation logic (~234K lines):

- Block connection and disconnection
- UTXO set management via `CCoinsView`
- Chainstate management
- Reorg handling
- Script verification

**Key Structures:**
- `CBlockIndex` - Index of all known blocks
- `CChainState` - State of a chain (UTXO set, block index)
- `ChainstateManager` - Manages multiple chainstates

### 3. Mempool

**Location:** `/src/txmempool.cpp/h`

Transaction memory pool (~50K lines):

- Stores unconfirmed transactions
- Maintains ancestor/descendant relationships
- Fee estimation
- Replace-by-fee (RBF) logic
- Package validation

### 4. P2P Network

**Location:** `/src/net.cpp/h`, `/src/net_processing.cpp/h`

P2P networking (~352K lines combined):

- Connection management
- Message serialization/deserialization
- Peer banning and eviction
- Block and transaction relay
- Address propagation
- Tor and I2P support

**Message Flow:**
1. `CConnman` handles socket-level networking
2. `net_processing.cpp` handles application-level message processing
3. Messages defined in `/src/protocol.h`

### 5. Wallet

**Location:** `/src/wallet/`

Wallet functionality (~500K+ lines):

- Key management (HD wallets, descriptors)
- UTXO tracking
- Transaction creation and signing
- Fee estimation and coin selection
- Backup and recovery
- Hardware wallet support (external signers)

**Database Backends:**
- Berkeley DB (legacy)
- SQLite (modern, default for new wallets)

### 6. RPC Interface

**Location:** `/src/rpc/`, `/src/wallet/rpc*.cpp`

JSON-RPC server (~600K+ lines):

- Blockchain queries
- Wallet operations
- Mining commands
- Network information
- Raw transaction manipulation

**Key Components:**
- `rpc/server.cpp` - RPC server infrastructure
- `rpc/blockchain.cpp` - Blockchain queries
- `wallet/rpcwallet.cpp` - Wallet commands

### 7. Script Engine

**Location:** `/src/script/`

Bitcoin Script interpreter (~88K lines):

- Script execution engine
- Signature verification
- Standard script types (P2PKH, P2SH, P2WPKH, P2WSH, P2TR)
- Output descriptors
- Miniscript support

### 8. Qt GUI

**Location:** `/src/qt/`

Qt-based graphical interface (131 files):

- Main window and dialogs
- Wallet view and transaction history
- Send/receive interfaces
- Coin control
- Console for RPC commands

---

## Build System

### GNU Autotools

Bitcoin Core uses the traditional Unix build system:

```bash
./autogen.sh        # Generate configure script
./configure         # Configure build (check dependencies)
make                # Build
make check          # Run unit tests
make install        # Install binaries
```

### Key Configuration Files

| File | Purpose |
|------|---------|
| `configure.ac` | Autoconf configuration (~2000 lines) |
| `Makefile.am` | Top-level Automake file |
| `src/Makefile.am` | Main source Makefile |
| `src/Makefile.*.include` | Component-specific build rules |

### Important Configure Options

```bash
# Development
./configure --enable-debug          # Debug build with -g, DEBUG_LOCKORDER
./configure --enable-werror         # Treat warnings as errors
./configure --enable-lcov           # Code coverage

# Features
./configure --disable-wallet        # Build without wallet
./configure --with-gui=no           # Build without GUI
./configure --disable-tests         # Skip test binaries

# Optimization
./configure --enable-lto            # Link-time optimization
./configure --with-sanitizers=address,undefined  # Sanitizers

# Dependencies
./configure --with-incompatible-bdb # Allow incompatible BDB version
./configure BDB_LIBS=... BDB_CFLAGS=...  # Custom BDB location
```

### Dependency Management

The `/depends/` system provides deterministic, cross-platform dependency building:

```bash
cd depends
make HOST=x86_64-w64-mingw32   # Windows cross-compile
cd ..
./configure --prefix=$PWD/depends/x86_64-w64-mingw32
make
```

Supports: Linux, Windows, macOS, Android, BSD variants

### Alternative Build: Visual Studio

Windows developers can use `/build_msvc/` for Visual Studio builds.

---

## Testing Infrastructure

### Test Pyramid

```
        ┌─────────────┐
        │   Manual    │  - Manual QA testing
        │   Testing   │
        ├─────────────┤
        │  Functional │  - 184 Python integration tests
        │    Tests    │  - Full node behavior
        ├─────────────┤
        │    Fuzz     │  - Automated fuzzing
        │   Testing   │  - Security testing
        ├─────────────┤
        │    Unit     │  - 100+ C++ Boost tests
        │   Tests     │  - Component testing
        └─────────────┘
```

### Unit Tests

**Location:** `/src/test/`
**Framework:** Boost Test
**Executable:** `test_bitcoin`

```bash
make check                      # Run all unit tests
src/test/test_bitcoin           # Run directly
src/test/test_bitcoin --log_level=all  # Verbose output
src/test/test_bitcoin --run_test=validation_tests  # Specific suite
```

**Coverage:**
- ~100+ test files
- Tests for all major components
- Deterministic, fast execution
- Run in CI on every commit

**Key Test Files:**
- `validation_tests.cpp` - Core validation logic
- `transaction_tests.cpp` - Transaction handling
- `script_tests.cpp` - Script interpreter (~105K lines)
- `wallet_tests.cpp` - Wallet functionality

### Functional Tests

**Location:** `/test/functional/`
**Framework:** Python-based
**Count:** 184 test scripts (~42K lines)

```bash
test/functional/test_runner.py              # Run all tests
test/functional/test_runner.py feature_rbf  # Run specific test
test/functional/test_runner.py --extended   # Extended test suite
test/functional/test_runner.py --coverage   # RPC coverage report
test/functional/test_runner.py --jobs=8     # Parallel execution
```

**Test Categories:**
- `feature_*.py` - Full feature tests
- `p2p_*.py` - P2P protocol tests
- `rpc_*.py` - RPC interface tests
- `wallet_*.py` - Wallet functionality
- `mining_*.py` - Mining tests
- `mempool_*.py` - Mempool behavior
- `interface_*.py` - REST/ZMQ tests

**Test Framework:**
- `/test/functional/test_framework/` - Framework code
- Spins up real bitcoind nodes
- Tests via RPC and P2P
- Simulates network conditions

### Fuzz Tests

**Location:** `/src/test/fuzz/`
**Purpose:** Automated security testing

Fuzz tests feed random inputs to components to find:
- Crashes
- Memory errors
- Assertion failures
- Undefined behavior

**Integration:** Can use libFuzzer, AFL, or Honggfuzz

### Lint Tests

**Location:** `/test/lint/`

Static analysis and style checks:

```bash
test/lint/lint-all.sh                    # Run all linters
test/lint/lint-python.sh                 # Python linting
test/lint/lint-shell.sh                  # Shell script linting
test/lint/lint-circular-dependencies.sh  # Dependency cycles
test/lint/lint-whitespace.sh             # Whitespace issues
```

**Linters:**
- flake8, mypy (Python)
- ShellCheck (shell scripts)
- codespell (spelling)
- Custom checks (includes, format strings, etc.)

### Benchmarks

**Location:** `/src/bench/`
**Executable:** `bench_bitcoin`

Performance regression testing:

```bash
src/bench/bench_bitcoin              # Run all benchmarks
src/bench/bench_bitcoin --filter=Base58  # Specific benchmark
```

**Coverage:**
- Cryptographic operations
- Script verification
- Mempool operations
- Coin selection
- Address management

---

## Development Workflows

### Contributor Workflow

Bitcoin Core follows the "contributor workflow":

1. **Fork** the repository
2. **Create** a topic branch
3. **Commit** changes (atomic, hygienic commits)
4. **Push** to your fork
5. **Create** pull request
6. **Address** review feedback
7. **Squash** fixup commits if needed
8. **Wait** for merge by maintainers

### Branch Structure

- `master` - Main development branch (regularly built and tested)
- Release branches (e.g., `0.21`, `22.x`) - For maintenance releases
- Topic branches - For individual PRs

**Important:** The `master` branch is NOT guaranteed to be stable. Use tagged releases for production.

### Commit Guidelines

**Commit Message Format:**

```
<component>: <short description> (50 chars max)

<detailed explanation of what and why, not how>
<separate paragraphs with blank lines>

<optional references: refs #1234, fixes #5678>
```

**Component Prefixes:**
- `consensus` - Consensus-critical changes
- `validation` - Validation code
- `net` or `p2p` - Network/P2P code
- `wallet` - Wallet functionality
- `rpc`, `rest`, `zmq` - API changes
- `qt` or `gui` - GUI changes
- `test`, `qa`, `ci` - Testing/CI
- `build` - Build system
- `doc` - Documentation
- `refactor` - Refactoring (no behavior change)
- `script` - Scripts and tools

**Commit Requirements:**
- Atomic commits (one logical change)
- Each commit builds successfully
- No warnings, errors, or test failures
- Verbose messages explaining **why**, not just **what**
- No `@` mentions in commit messages
- Reference issues: `refs #1234` or `fixes #4321`

### Pull Request Guidelines

**PR Title Format:**

```
<component>: <description>
```

**Examples:**
```
consensus: Add new opcode for BIP-XXXX OP_CHECKAWESOMESIG
net: Automatically create onion service, listen on Tor
qt: Add fee bump button
wallet: Implement descriptor wallets
```

**PR Description:**
- Explain **what** the change does
- Explain **why** it's needed
- Include justification and reasoning
- Reference related discussions
- No `@` mentions in description (comment instead)
- Include test plan for complex changes

**WIP PRs:**
- Prefix title with `[WIP]`
- Use GitHub task lists for pending items

### Code Review Process

**Review Types:**

1. **Concept ACK/NACK** - Agree/disagree with the goal
2. **Approach ACK/NACK** - Agree/disagree with the approach
3. **Code Review ACK** - Reviewed and tested the code

**Review Language:**
```
ACK <commit-hash> - I have tested the code
ACK <commit-hash> - I have reviewed it and it looks OK
nit: <minor non-blocking issue>
```

**Review Standards:**
- Consensus code requires extensive review
- Security-critical code requires extra scrutiny
- Large refactors may be rejected if too complex
- Improvements must warrant the review effort

### Testing Before Submission

**Required:**

```bash
# 1. Build successfully
make

# 2. Run unit tests
make check

# 3. Run functional tests
test/functional/test_runner.py

# 4. Run linters
test/lint/lint-all.sh

# 5. Check for circular dependencies
test/lint/lint-circular-dependencies.sh
```

**Recommended:**

```bash
# Format check
git diff -U0 HEAD~1.. | contrib/devtools/clang-format-diff.py -p1

# Build with various configurations
./configure --disable-wallet && make check
./configure --with-gui=no && make check
./configure --enable-debug && make check
```

### Scripted Diffs

For mechanical refactoring, use scripted-diff commits:

```
scripted-diff: Rename Foo to Bar

-BEGIN VERIFY SCRIPT-
sed -i 's/Foo/Bar/g' $(git ls-files '*.cpp' '*.h')
-END VERIFY SCRIPT-
```

The CI verifies these scripts produce the exact commit.

### Git Operations

**Rebasing:**

```bash
git fetch upstream
git rebase upstream/master
git push -f
```

**Squashing:**

```bash
git rebase -i HEAD~n  # n = number of commits
# Mark commits as 'squash' or 'fixup'
git push -f
```

**Important:**
- Keep git history clean
- No merge commits for code changes (only for merges)
- Force-push is normal for PR branches
- Use `git range-diff` to help reviewers after force-push

---

## Code Style and Conventions

### C++ Style

#### Indentation & Formatting

Enforced by `/src/.clang-format`:

```cpp
// 4 spaces, no tabs
// Braces on new lines for classes/functions
class Foo
{
    void Bar()
    {
        // Function body
    }
};

// Braces on same line for control structures
if (condition) {
    // do something
} else {
    // do something else
}

// No extra spaces in parentheses
if (x == 5) {  // Good

if ( x == 5 ) {  // Bad

// Space after control keywords, not after function names
if (condition)      // Good
functionName(arg)   // Good
if(condition)       // Bad
functionName (arg)  // Bad
```

#### Naming Conventions

```cpp
// Variables and namespaces: snake_case
int transaction_count;
std::string peer_address;

// Class member variables: m_ prefix
class Wallet {
    int m_balance;
    std::string m_name;
};

// Global variables: g_ prefix
int g_peer_count;

// Constants: ALL_CAPS
const int MAX_BLOCK_SIZE = 1000000;

// Classes and functions: PascalCase
class TransactionPool {};
void ProcessBlock() {}

// No C prefix for classes
class CWallet {};  // Old style (exists in codebase)
class Wallet {};   // New style (preferred)
```

#### Type Usage

```cpp
// Prefer nullptr over NULL
void* ptr = nullptr;  // Good
void* ptr = NULL;     // Bad

// Prefer ++i over i++
for (int i = 0; i < n; ++i) {}

// Prefer static_assert over assert for compile-time checks
static_assert(sizeof(int) == 4);

// Use explicit for single-argument constructors
class Foo {
    explicit Foo(int x);  // Prevents implicit conversion
};

// Use uint8_t/int8_t, not bare char
uint8_t data[32];  // Good
char data[32];     // Bad (except for C APIs)

// Prefer enum class over enum
enum class Color { Red, Green, Blue };  // Good
enum Color { Red, Green, Blue };        // Avoid
```

#### C++ Best Practices

```cpp
// Initialize members in declaration
class Foo {
    int m_count{0};
    std::string m_name{"default"};
};

// Use RAII for resource management
{
    std::unique_ptr<Foo> ptr = std::make_unique<Foo>();
    // Automatic cleanup
}

// Use Span for flexible function arguments
void Process(Span<const int> data);  // Good - works with any container
void Process(const std::vector<int>& data);  // Limited to vector

// Don't use using namespace
using namespace std;  // BAD
std::string s;        // GOOD

// Terminate namespaces with comments
namespace bitcoin {
    // ...
} // namespace bitcoin
```

#### Thread Safety

```cpp
// Use thread safety annotations
class Mempool {
public:
    mutable Mutex cs;

    void AddTransaction(...) EXCLUSIVE_LOCKS_REQUIRED(cs);
    int GetSize() const LOCKS_EXCLUDED(cs);
};

// Runtime assertions in implementation
void Mempool::AddTransaction(...) {
    AssertLockHeld(cs);
    // ...
}

// Prefer Mutex over RecursiveMutex
Mutex cs;              // Preferred
RecursiveMutex cs;     // Use only when necessary
```

#### Error Handling

```cpp
// Use CHECK_NONFATAL for recoverable errors
if (!ptr) {
    throw std::runtime_error(CHECK_NONFATAL(false), "Pointer is null");
}

// Use assert/Assert for unrecoverable bugs
assert(ptr != nullptr);  // Crashes if false

// Use Assume for assumptions that don't break safety
Assume(initialized);  // Logs in debug, silent in release
```

### Python Style (Functional Tests)

Follow PEP-8 with Bitcoin Core specifics:

```python
# Use type hints
def process_block(block: CBlock) -> bool:
    pass

# Use f-strings for formatting
message = f"Block height: {height}"

# Module-level docstring
"""Test block validation with invalid transactions."""

# Logging instead of comments
self.log.info("Creating block with 100 transactions")

# Method organization in test classes
class MyTest(BitcoinTestFramework):
    def set_test_params(self):      # First
        pass

    def setup_network(self):         # Then setup methods
        pass

    def helper_method(self):         # Then helpers
        pass

    def run_test(self):              # Finally run_test
        pass
```

### Doxygen Comments

```cpp
/**
 * Brief description of function
 *
 * Detailed description if needed
 *
 * @param[in]  input_param  Description
 * @param[out] output_param Description
 * @return Description of return value
 * @throws ExceptionType when...
 * @pre  Preconditions
 * @post Postconditions
 */
bool ProcessTransaction(const CTransaction& tx, std::string& error);

//! Brief description of member variable
int m_count;

int m_value; //!< Alternative style after member
```

### Shell Scripts

```bash
#!/usr/bin/env bash  # Preferred over #!/bin/bash

# Use set for safety
set -euo pipefail

# Quote variables
file_path="/path/to/file"
cat "$file_path"  # Good
cat $file_path    # Bad
```

---

## Key Concepts

### Consensus vs. Policy

**Consensus Rules:** Rules that all nodes must agree on
- Block size limits
- Transaction validity
- Script execution
- Proof-of-work requirements

**Policy Rules:** Local node preferences
- Minimum relay fee
- Mempool limits
- Transaction prioritization

**Critical:** Never confuse the two. Consensus changes require BIPs and network-wide coordination.

### UTXO Model

Bitcoin uses an Unspent Transaction Output (UTXO) model:

- Transactions consume inputs (previous UTXOs)
- Transactions create outputs (new UTXOs)
- The UTXO set is the current state
- Stored in `/src/coins.cpp` using LevelDB

### Chain State

Key data structures:

```cpp
CBlockIndex    // Index of all known blocks
CChain         // Active chain of blocks
CCoinsView     // UTXO set interface
CChainState    // Complete chain state (UTXO + block index)
```

### Descriptor Wallets

Modern wallet type using output descriptors:

- Scriptable wallet policies
- Better backup/recovery
- More flexible than legacy wallets
- See `/src/script/descriptor.cpp`

### Locking Order

Bitcoin Core is multi-threaded with strict locking order:

- Compile with `-DDEBUG_LOCKORDER` (enabled in debug builds)
- Common locks: `cs_main` (validation), `cs_wallet` (wallet), `cs` (mempool)
- Lock order violations cause deadlocks
- See `src/sync.h` for lock annotations

---

## AI Assistant Guidelines

### When Working with Bitcoin Core

1. **Read Before Writing**
   - ALWAYS read files before editing
   - Understand existing patterns
   - Match the surrounding code style (except for new style in new code)

2. **Understand Context**
   - Bitcoin Core has 10+ years of development
   - Patterns may exist for subtle security reasons
   - Check git blame and history for context
   - Read related tests to understand behavior

3. **Consensus Code: Extreme Caution**
   - Files in `/src/consensus/` are consensus-critical
   - Changes can cause chain splits
   - Require extensive review and testing
   - Usually need a BIP
   - When in doubt, ask for human review

4. **Testing is Mandatory**
   - Unit tests for new code
   - Functional tests for features
   - Update existing tests when changing behavior
   - Ensure `make check` passes
   - Run relevant functional tests

5. **Security Mindset**
   - Validate inputs at boundaries
   - Avoid buffer overflows
   - Check for integer overflow/underflow
   - Be careful with serialization/deserialization
   - No user input should reach consensus code unvalidated

6. **Don't Over-Engineer**
   - Keep changes minimal and focused
   - Don't add "nice to have" features
   - Don't refactor code you're not changing
   - No premature abstractions
   - No backwards-compatibility hacks for removed code

7. **RPC Changes**
   - New features → RPC first, GUI later
   - Follow RPC naming conventions (lowercase)
   - Update `vRPCConvertParams` in `rpc/client.cpp`
   - Document in RPC help text
   - Add release notes

8. **Wallet Changes**
   - Test with `-disablewallet`
   - Only include BDB headers when `ENABLE_WALLET` is set
   - Consider descriptor wallets vs. legacy wallets
   - Update wallet tests

9. **GUI Changes**
   - Avoid blocking operations in GUI thread
   - Use worker threads for heavy operations
   - Don't manipulate dialogs from model code
   - Test on multiple platforms if possible

10. **Subtrees**
    - `/src/secp256k1/`, `/src/leveldb/`, etc. are external
    - Don't modify directly
    - Changes should go upstream
    - Exception: bugfixes may be PRed to subtree

### Common Tasks

#### Adding a New RPC Command

1. Add function to appropriate file in `/src/rpc/` or `/src/wallet/rpc*.cpp`
2. Register in command table (`src/rpc/register.h`)
3. Add argument conversion to `vRPCConvertParams` (`src/rpc/client.cpp`)
4. Write unit tests (`src/test/rpc_tests.cpp`)
5. Write functional tests (`test/functional/rpc_*.py`)
6. Update documentation
7. Add release notes

#### Adding a Functional Test

1. Create `test/functional/feature_mytest.py`
2. Subclass `BitcoinTestFramework`
3. Implement required methods:
   ```python
   def set_test_params(self):
       self.num_nodes = 1

   def run_test(self):
       # Test logic here
   ```
4. Add to `test/functional/test_runner.py` if not auto-discovered

#### Fixing a Bug

1. Write a test that reproduces the bug
2. Verify test fails
3. Fix the bug
4. Verify test passes
5. Check no other tests break
6. Consider adding regression test

#### Refactoring Code

1. Don't mix refactoring with behavior changes
2. Each commit should be one type: code move, style fix, or refactoring
3. Prove no behavior change (add tests first)
4. Consider scripted-diff for mechanical changes
5. Keep PRs focused and small

---

## Common Pitfalls

### Build & Compilation

❌ **Including BDB headers without wallet guard**
```cpp
#include <db_cxx.h>  // WRONG - breaks --disable-wallet builds
```

✅ **Correct:**
```cpp
#ifdef ENABLE_WALLET
#include <db_cxx.h>
#endif
```

❌ **Using locale-dependent functions**
```cpp
atoi(str)  // WRONG - locale dependent
```

✅ **Correct:**
```cpp
ParseInt32(str, &result)  // Correct - locale independent
```

### Thread Safety

❌ **Locking in wrong scope**
```cpp
TRY_LOCK(cs, lock);
{
    // Lock already released!
}
```

✅ **Correct:**
```cpp
{
    TRY_LOCK(cs, lock);
    // Lock active here
}
```

❌ **Inconsistent lock order**
```cpp
// Thread 1
LOCK(cs_main);
LOCK(cs_wallet);

// Thread 2
LOCK(cs_wallet);  // Different order = deadlock!
LOCK(cs_main);
```

### Data Structures

❌ **Using [] on const map**
```cpp
const std::map<int, int>& map = GetMap();
int val = map[5];  // WRONG - may insert!
```

✅ **Correct:**
```cpp
int val = map.find(5)->second;  // Correct
```

❌ **Out of bounds vector access**
```cpp
std::vector<int> vec;
int* ptr = &vec[0];  // WRONG if empty!
```

✅ **Correct:**
```cpp
int* ptr = vec.data();  // Correct
```

### Serialization

❌ **Changing serialization format**
```cpp
// Old: READWRITE(nVersion);
// New: READWRITE(VARINT(nVersion));  // BREAKS CONSENSUS!
```

Serialization format changes can break consensus. Extreme caution required.

### Testing

❌ **Assertions with side effects**
```cpp
assert(ProcessBlock(block));  // WRONG - assert may be disabled
```

✅ **Correct:**
```cpp
bool result = ProcessBlock(block);
assert(result);
```

❌ **Not checking test failures**
```cpp
make  // Build succeeded, ship it!
```

✅ **Correct:**
```bash
make && make check && test/functional/test_runner.py
```

### Git & Commits

❌ **Vague commit messages**
```
Fixed bug
Updated code
Changes
```

✅ **Correct:**
```
validation: Fix off-by-one in block height check

The height check in CheckBlock was using <= instead of <,
causing valid blocks at height MAX_HEIGHT to be rejected.

Fixes #12345
```

---

## Useful Commands

### Building

```bash
# Quick build
./autogen.sh && ./configure && make -j$(nproc)

# Debug build
./configure --enable-debug && make -j$(nproc)

# Clean rebuild
make clean && make -j$(nproc)

# Build specific target
make src/bitcoind
make src/qt/bitcoin-qt
```

### Testing

```bash
# Unit tests
make check                                    # All unit tests
src/test/test_bitcoin --list_content          # List test suites
src/test/test_bitcoin --run_test=wallet_tests # Specific suite

# Functional tests
test/functional/test_runner.py                     # All
test/functional/test_runner.py wallet_basic        # Specific
test/functional/test_runner.py --extended          # Extended suite
test/functional/test_runner.py --coverage          # RPC coverage
test/functional/test_runner.py --help              # Options

# Linting
test/lint/lint-all.sh                         # All linters
test/lint/lint-python.sh                      # Python only
test/lint/lint-circular-dependencies.sh       # Check cycles

# Benchmarks
src/bench/bench_bitcoin                       # All benchmarks
src/bench/bench_bitcoin --filter=Base58       # Specific
```

### Code Navigation

```bash
# Find function definition
git grep "^void ProcessBlock"

# Find function calls
git grep "ProcessBlock("

# Find class definition
git grep "^class CBlock"

# Find all files including a header
git grep "#include <validation.h>"

# Find TODO/FIXME comments
git grep -E "TODO|FIXME"
```

### Git Operations

```bash
# Update from upstream
git fetch upstream
git rebase upstream/master

# Interactive rebase (squash commits)
git rebase -i HEAD~5

# Check what changed
git diff upstream/master...HEAD

# Range diff after force push
git range-diff @{1}...

# Find when something changed
git log -S "function_name" --source --all

# Blame with commit messages
git blame -L 100,110 src/validation.cpp
```

### Debugging

```bash
# Debug build with symbols
./configure --enable-debug
make

# Run with logging
bitcoind -debug=net -debug=mempool

# Run with specific log categories
bitcoind -debug=1  # All categories

# Run tests with verbose logging
src/test/test_bitcoin --log_level=all

# Run functional test with debug
test/functional/feature_test.py --loglevel=debug
```

### Code Quality

```bash
# Format check
git diff -U0 HEAD~1.. | contrib/devtools/clang-format-diff.py -p1

# Apply formatting
git diff -U0 HEAD~1.. | contrib/devtools/clang-format-diff.py -p1 -i

# Check circular dependencies
test/lint/lint-circular-dependencies.sh

# Check includes
test/lint/lint-includes.sh

# Spell check
codespell -S ".git/*,*.po"
```

### Performance Profiling

```bash
# Build with profiling
./configure --enable-gprof && make

# Run with perf
perf record -g src/bitcoind
perf report

# Valgrind
valgrind --leak-check=full src/test/test_bitcoin
```

---

## Additional Resources

### Documentation

- **Main README:** `/README.md`
- **Contributing:** `/CONTRIBUTING.md`
- **Developer Notes:** `/doc/developer-notes.md`
- **Build Instructions:** `/doc/build-*.md`
- **API Documentation:**
  - RPC: `/doc/JSON-RPC-interface.md`
  - REST: `/doc/REST-interface.md`
  - ZMQ: `/doc/zmq.md`

### Online Resources

- **Official Site:** https://bitcoincore.org
- **GitHub:** https://github.com/bitcoin/bitcoin
- **Doxygen Docs:** https://doxygen.bitcoincore.org
- **IRC:** #bitcoin-core-dev on Libera Chat
- **PR Review Club:** https://bitcoincore.reviews

### Important Files to Read

1. `/doc/developer-notes.md` - Comprehensive developer guide
2. `/CONTRIBUTING.md` - Contribution workflow
3. `/src/validation.cpp` - Core validation logic
4. `/src/consensus/` - Consensus rules
5. `/test/functional/example_test.py` - Test example

### Communication Channels

- **GitHub Issues:** Bug reports and feature requests
- **Pull Requests:** Code review and discussion
- **IRC (#bitcoin-core-dev):** Real-time development chat
- **Mailing List:** bitcoin-dev for protocol discussions

---

## Document Maintenance

This document should be updated when:

- Major architectural changes occur
- Build system changes
- Testing infrastructure changes
- New subsystems are added
- Coding conventions change

To update this document:

1. Test that instructions still work
2. Update version numbers and dates
3. Add new sections for new features
4. Remove outdated information
5. Keep examples current with codebase

---

**Document Version:** 1.0
**Created:** December 2025
**For Bitcoin Core:** v22.99.0 (development)

This document is intended to help AI assistants understand and work effectively with the Bitcoin Core codebase. It should be read alongside the official developer documentation in `/doc/`.
