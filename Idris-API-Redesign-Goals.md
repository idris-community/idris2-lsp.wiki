# Idris API Redesign Goals
- Decouple from REPL/IDE Mode
- Check as you type
- Documentation
- Multithreaded?
- Process notifications?
- Streaming results?
## File Management
- Handle multiple loaded files
- Handle files not on disk
- Support incremental changes
## Diagnostics
- REPL IDE prints after every file load, but LSP can't access till after after every file is completed
- Use something similar to [LSP's Diagnostic](https://microsoft.github.io/language-server-protocol/specification#diagnostic) so LSP doesn't have to pattern match on all errors and warnings
## Code Actions
- Code actions should return a representation of changes to file(s):
  - Something like [LSP's TextDocumentEdit](https://microsoft.github.io/language-server-protocol/specification#textDocumentEdit) for single file edits
  - Something like [LSP's WorkspaceEdit](https://microsoft.github.io/language-server-protocol/specification#workspaceEdit) for multi file edits
## Semantic Token
- Expose unified structure of in-order non-overlapping single-line tokens
- Partial?
- Delta?
## Autocompletion
## Workspace Symbols
## Document Highlights
## Find References
## Document Symbols
## Snippets
## REPL (Custom extension)
- What would REPL look like with multiple files loaded and check as you type?