# Learning Danish – Dansk Stamtræ (Family Tree)

A vocabulary learning exercise for Danish learners. The idea is simple: fill in your own family members' names alongside the Danish relationship words, so the language connects to real people you already know.

Danish is special in that it has **different words depending on which side of the family** someone is on — your father's mother is *farmor*, your mother's mother is *mormor*. This tree makes those distinctions visible.

---

## Files in this repository

| File | What it is |
|------|------------|
| `vocabulary/01-family-tree/family-tree.md` | The full exercise — vocabulary, tree diagram, legend, practice sentences, and word list |
| `vocabulary/01-family-tree/family-tree-mermaid.txt` | Just the diagram code, ready to paste into Mermaid Live Editor |

---

## How to visualize the family tree

> **Quickest option:** if you are reading this on GitHub, just open [`vocabulary/01-family-tree/family-tree.md`](vocabulary/01-family-tree/family-tree.md) — GitHub renders the diagram automatically, no tools needed.

---

### Option A — Mermaid Live Editor (diagram only, no account, no install)

Best when you want to **edit and immediately see** just the diagram.

1. Open **[mermaid.live](https://mermaid.live)** in your browser
2. Open the file `vocabulary/01-family-tree/family-tree-mermaid.txt` in any text editor (Notepad is fine)
3. Select all the text (`Ctrl+A`) and copy it (`Ctrl+C`)
4. In Mermaid Live Editor, clear the left panel and paste your code (`Ctrl+V`)
5. The diagram appears instantly on the right

> The diagram is color-coded: grandparents, parents, siblings, in-laws, step-family, and grandchildren each have their own color.

---

### Option B — StackEdit (full markdown + diagram, no account, no install)

Best when you want to read the **full document** — vocabulary tables, legend, practice sentences, and diagram — all rendered together in a browser.

1. Open **[stackedit.io/app#](https://stackedit.io/app#)** in your browser
2. Dismiss or close the welcome document if one appears
3. Open `vocabulary/01-family-tree/family-tree.md` in any text editor, select all (`Ctrl+A`) and copy (`Ctrl+C`)
4. In StackEdit, click the folder icon (top right) → **New file**
5. Paste your content (`Ctrl+V`) into the editor on the left
6. The fully rendered document — including the family tree diagram — appears on the right

---

### Option C — VS Code with Mermaid preview (for those who want to edit comfortably)

1. Install [Visual Studio Code](https://code.visualstudio.com/) (free)
2. Install the extension **Markdown Preview Mermaid Support** by Matt Bierner
   - Open VS Code → press `Ctrl+Shift+X` → search for the extension name → click Install
3. Open `vocabulary/01-family-tree/family-tree.md` in VS Code
4. Press `Ctrl+Shift+V` to open the preview panel
5. The diagram renders inside the markdown document alongside the vocabulary and practice exercises

---

## How to fill in your family's names

Open `vocabulary/01-family-tree/family-tree-mermaid.txt` (or the diagram section inside `family-tree.md`) in a text editor. Find the node you want to update and replace `___` with the person's name.

**Example — before:**
```
FM["👵 farmor<br>(father's mother)<br>⚡ side-specific<br>Navn: ___"]
```

**Example — after:**
```
FM["👵 farmor<br>(father's mother)<br>⚡ side-specific<br>Navn: Agnes"]
```

Do this for as many family members as you like. Nodes you leave as `___` simply stay blank — there is no need to fill every one.

### Tips
- Only edit the part after `Navn: ` — leave everything else on that line unchanged
- Save the file, then paste into Mermaid Live Editor again to see the updated diagram
- If your name contains a special character like `"`, replace it with `'` to avoid breaking the diagram

---

## What the symbols mean

| Symbol | Meaning |
|--------|---------|
| ⚡ | **Side-specific** — Danish has a unique word depending on whether the relative is on your father's or mother's side |
| 🔄 | **No distinction** — same Danish word regardless of side or direction |
| `───` | Marriage / partnership |
| `┄┄┄` | Step-relationship (*stedfamilie*) |

---

## About this project

This repository is a personal learning portfolio covering data analytics, information modelling, and AI — applied to topics with everyday relevance. The family tree exercise is a starting point: a small, concrete project that combines structured data (a graph), a domain-specific vocabulary (Danish kinship terms), and a non-technical audience in mind.

Contributions, corrections, and forks are welcome.
