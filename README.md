# Groot - A Simple Version Control System

Groot is a lightweight, Git-inspired version control system built with Node.js. It provides basic version control functionality including file staging, commits, history tracking, and diff visualization.

## Features

- ✅ Initialize repositories
- ✅ Add files to staging area
- ✅ Create commits with messages
- ✅ View commit history
- ✅ Show commit differences with colorized output
- ✅ SHA-1 based object storage
- ✅ Parent-child commit relationships

## Prerequisites

- Node.js (version 14 or higher)
- npm

## Installation

1. Clone or download this repository:

```bash
git clone <repository-url>
cd Groot
```

2. Install dependencies:

```bash
npm install
```

## How It Works

### Directory Structure

When you initialize a Groot repository, it creates:

```
.groot/
├── objects/     # Stores file contents and commit data
├── HEAD         # Points to the current commit
└── index        # Staging area (JSON array)
```

### File Storage

- Files are hashed using SHA-1
- Content is stored in `.groot/objects/` using the hash as filename
- Commits are also stored as objects with their own hash

### Commit Structure

Each commit contains:

```json
{
  "timeStamp": "2024-01-01T12:00:00.000Z",
  "message": "Commit message",
  "files": [{ "path": "file.txt", "hash": "abc123..." }],
  "parent": "parent-commit-hash"
}
```

## Example Workflow

```bash
# Initialize repository
node groot.mjs init

# Add some files
echo "Hello World" > hello.txt
echo "Goodbye World" > goodbye.txt

# Stage files
node groot.mjs add hello.txt
node groot.mjs add goodbye.txt

# Create commit
node groot.mjs commit "Add greeting files"

# View history
node groot.mjs log

# Make changes and commit again
echo "Hello Universe" > hello.txt
node groot.mjs add hello.txt
node groot.mjs commit "Update greeting"

# View differences
node groot.mjs show <latest-commit-hash>
```

## Dependencies

- **chalk**: For colorized terminal output
- **commander**: For CLI command parsing
- **diff**: For generating file differences

## Limitations

- No branching support
- No remote repository functionality
- No merge capabilities
- No file deletion tracking
- Windows-specific path handling may need adjustment for other OS

## Technical Details

### Hashing

Uses SHA-1 for content addressing, similar to Git.

### Diff Algorithm

Implements line-by-line diff with:

- 🟢 Green for additions
- 🔴 Red for deletions
- ⚪ Gray for unchanged lines

### Error Handling

- Graceful handling of missing files
- Proper error messages for invalid operations
- Safe file operations with appropriate flags

---
