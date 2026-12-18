# Three-Phase Rust Learning Journey

A progressive, hands-on path from Rust fundamentals to an AI-augmented web application with MCP integration. Designed for someone with basic programming experience but no prior Rust knowledge. Emphasizes ownership, borrowing, and error handling throughout.

**Target audience**: Rust beginners → intermediate developers, CLI/self-hosters, and those exploring AI/MCP integration.

## Phase 1: Fundamentals with CLI and Text Editor (1–2 weeks)

**Objective**: Master core Rust syntax, ownership, I/O, and error handling by building a simple CLI note-taker that reads from stdin and writes to both the console and a file. Use only the terminal and Vim (or similar) for a pure foundational experience.

### Setup (Ubuntu & macOS)
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
rustc --version

# Ubuntu extras
sudo apt update && sudo apt install build-essential vim

# macOS extras (if needed)
xcode-select --install
```

Create the project:
```bash
cargo new note_taker --bin
cd note_taker
vim src/main.rs
```

### Key Concepts
- Variables, mutability, `String` vs `&str`
- Ownership and borrowing
- `Result` and the `?` operator
- `std::io` and `std::fs`

### Implementation Sketch
```rust
use std::io::{self, BufRead, Write};
use std::fs::File;

fn main() -> io::Result<()> {
    let stdin = io::stdin();
    let mut file = File::create("notes.txt")?;
    println!("Enter notes (type 'exit' to quit):");

    for line in stdin.lines() {
        let line = line?;
        if line.trim() == "exit" { break; }
        println!("Added: {}", line);
        writeln!(file, "{}", line)?;
    }
    Ok(())
}
```

### Exercises
- Append instead of overwrite (`OpenOptions`)
- Skip empty lines
- Read the file back and display it
- Accept an optional filename via `std::env::args()`

**Resources**: Rust Book chapters 1–6.

## Phase 2: Intermediate — IDE, JSON, and Simple Web Dashboard (2–3 weeks)

**Objective**: Move to crates, serialization, and a lightweight web server. Build a task list that loads from JSON, processes it, writes an output file, and serves a simple HTML dashboard.

### Setup
- Install JetBrains **RustRover** (free Community edition is sufficient).
- Add dependencies to `Cargo.toml`:
  ```toml
  [dependencies]
  serde = { version = "1", features = ["derive"] }
  serde_json = "1"
  rocket = "0.5"
  ```

### Core Data Model
```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    task: String,
    done: bool,
}
```

### Implementation Outline
1. Read `tasks.json` with `serde_json::from_reader`.
2. Process / update tasks.
3. Write `output.json`.
4. Serve a basic HTML dashboard with Rocket (static or simple templating).

### Exercises
- Add a POST endpoint to update task status.
- Improve error handling for bad JSON.
- Explore Handlebars or Askama for cleaner templates.

**Resources**: Rust Book chapters 7–12, Serde docs, Rocket guide.

## Phase 3: Advanced — AI Features and MCP Server (3–4 weeks)

**Objective**: Extend the Phase 2 app with lightweight AI analysis and expose it as an MCP server so external agents (Claude, local models, etc.) can query or update tasks.

### Modern Approach (2026)
Prefer these patterns over the original placeholders:
- For simple AI: call a local Ollama model via `reqwest` or use the `ollama-rs` crate rather than heavy `tch-rs` bindings.
- For MCP: use a maintained Rust MCP server library (check crates.io for current options such as `rmcp` or community MCP crates). The official MCP specification is at https://modelcontextprotocol.io.

### Conceptual Structure
- Add an `analyze_tasks` function that sends task text to a local model and attaches a category or sentiment.
- Expose `get_tasks`, `update_task`, and the JSON file as MCP tools/resources.
- Run the MCP server on stdio (standard for Claude Desktop / local agents) or a local port.

### Exercises
- Secure tool calls with simple auth or allow-lists.
- Add a background task that periodically re-analyzes open items.
- Connect the MCP server to Claude Desktop or an Ollama-based agent and test end-to-end.

**Resources**:
- Official Rust Book (async chapter)
- MCP Introduction: https://modelcontextprotocol.io/introduction
- crates.io for current MCP and Ollama crates

## Documentation & Further Study
- The Rust Programming Language Book — https://doc.rust-lang.org/book/
- Rust by Example — https://doc.rust-lang.org/rust-by-example/
- Cargo Book — https://doc.rust-lang.org/cargo/
- Serde — https://serde.rs/
- Model Context Protocol — https://modelcontextprotocol.io

### Projects Worth Studying
- Actix Web or Axum (modern async web alternatives to Rocket)
- Tokio
- Official MCP example servers
- Redox OS (large-scale Rust inspiration)

---

**Notes for modernization**: Phase 3 originally referenced early/experimental crates (`tch`, placeholder `rust-mcp-server`). Prefer current Ollama + official MCP crates for practicality on consumer hardware. The progressive structure (CLI → IDE + web → AI/MCP) remains excellent.
