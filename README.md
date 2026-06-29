# Scope Visualizer 

> **A human-cognitive-limit-aware interface for AI-generated code.**

---

## The Problem

AI can now generate thousands of lines of code in seconds.  
Humans cannot understand thousands of lines of code in seconds.

This gap will only widen.

As we approach an era where AI authors entire systems, the bottleneck is no longer *writing* code — it is *understanding* it. No matter how advanced AI becomes, the human brain's working memory remains limited. We can hold roughly 7 items in mind at once. A modern AI-generated codebase holds millions.

**Scope Visualizer is a proposed answer to this problem.**

---

## The Approach

Instead of forcing humans to read code linearly — the way machines process it — Scope Visualizer restructures code around *human cognitive units*:

- **Scope blocks** become first-class visual objects
- **Nesting depth** is encoded in color, not indentation alone
- **Fold/unfold** lets you choose what to think about *right now*
- **Initial scan mode** walks you through each block one by one, asking: *do you need to see this?*

The goal is not to replace understanding — it is to make understanding *possible* at scale.

---

## Current Implementation: C Language

The current version (`c_scope_editor.html`) is a single-file, zero-dependency browser tool for C source code.

**Features:**
- Lexical parser that correctly handles strings, character literals, and comments
- 6-level color-coded scope depth badges (`{` and `}` annotated inline)
- Click-to-fold any block; collapsed blocks show line count
- Initial scan dialog — review each control-flow block before rendering
- Syntax highlighting (keywords, strings, comments, preprocessor directives, numbers)
- Debounced live re-analysis as you edit
- Expand all / Collapse all controls
- Block statistics (total blocks, currently folded)

**No build step. No dependencies. Open the HTML file in any browser.**

---

## The Larger Vision

C is only the beginning.

The cognitive problem exists in every language. The architecture of Scope Visualizer — parse → depth-map → render with human-scale controls — is language-agnostic by design.

```
C          ← current
Python     ← next natural target
JavaScript
Rust
Go
...        ← all languages, eventually
```

This tool is deliberately open-ended. The core insight belongs to anyone who needs it.

---

## Why This Matters Now

We are not waiting for the singularity.  
Developers today already face AI-generated pull requests they cannot fully review.  
Teams already ship code no single human completely understands.

**The interface between human cognition and AI-scale code needs to be built.  
This is one attempt to start.**

---

## Getting Started

```bash
# No installation required.
# Download c_scope_editor.html and open it in your browser.
```

1. Paste any C source code into the left panel
2. Click **▶ Analyze & Display**
3. Walk through the initial block scan
4. Navigate the color-coded scope view

---

## Contributing

This project welcomes contributors who want to extend Scope Visualizer to other languages.

Each language needs:
- A lexical parser (handle strings, comments, language-specific literals)
- A scope-depth mapper (not all languages use `{}` — Python uses indentation, etc.)
- Renderer integration (the display layer is already generic)

If you build a Python version, a Rust version, or anything else — **you are solving the same human problem in a new dialect.**

Open issues, open PRs, open discussions. All welcome.

---

## License

MIT — use it, extend it, build on it.

---

## Author

Developed in Fukui, Japan.  
Built with the belief that humans and AI can work together —  
but only if we design the interface for the human side.
