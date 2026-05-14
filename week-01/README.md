# Week 1 — Bash & Linux (Phase 1)

Your tracker: **~1–2 hours/day**, weekends = review + mini challenge.

Work inside `practice/` so you never risk system files.

```bash
cd /Users/ParmiJano/Desktop/aDNA/week-01/practice
```

---

## Monday — Unix navigation (`cd`, `ls`, `pwd`, `mkdir`)

**Goals:** Know where you are, list files, create folders.

| Command | What it does |
|--------|----------------|
| `pwd` | Print working directory (absolute path) |
| `ls` | List names in current directory |
| `ls -la` | Long listing + hidden files (`.*`) |
| `cd dirname` | Change into a subdirectory |
| `cd ..` | Parent directory |
| `cd ~` or `cd` | Home directory |
| `mkdir newdir` | Create one directory |
| `mkdir -p a/b/c` | Create nested directories |

**Do:** From `practice/`, create `monday/lab`, `cd` into it, `pwd`, `ls -la`, `cd` back with `cd ../..`.

---

## Tuesday — File ops (`cp`, `mv`, `rm`, `touch`)

**Goals:** Copy, move/rename, remove safely, create empty files.

| Command | What it does |
|--------|----------------|
| `touch file.txt` | Create empty file or update timestamp |
| `cp a b` | Copy file `a` to `b` |
| `cp -r dir1 dir2` | Copy directory recursively |
| `mv old new` | Move or rename |
| `rm file` | Delete file (no Trash) |
| `rm -r dir` | Delete directory — **dangerous**; prefer `rm -ri` for prompts |

**Do:** Copy `data/sample_reads.txt` to `tuesday/reads_copy.txt`. Rename it to `reads.txt`. Remove only inside `tuesday/` if you created test junk.

---

## Wednesday — Text tools (`cat`, `less`, `head`, `tail`, `wc`)

**Goals:** Inspect files without opening a GUI.

| Command | What it does |
|--------|----------------|
| `cat file` | Print whole file (small files only) |
| `less file` | Scrollable view (`q` to quit, `/` to search) |
| `head -n 5 file` | First 5 lines |
| `tail -n 5 file` | Last 5 lines |
| `wc -l file` | Line count |

**Do:** `head` and `tail` on `data/sample_reads.txt`. Count lines with `wc -l`.

---

## Thursday — `grep` & `find`

**Goals:** Find lines matching a pattern; find files by name.

| Command | What it does |
|--------|----------------|
| `grep pattern file` | Lines containing `pattern` |
| `grep -n pattern file` | Show line numbers |
| `grep -i pattern file` | Case-insensitive |
| `find . -name "*.txt"` | Files under `.` ending in `.txt` |

**Do:** `grep` for `PASS` in `data/sample_reads.txt`. `find . -name "*.txt"` from `practice/`.

---

## Friday — Pipes & redirection (`|`, `>`, `>>`)

**Goals:** Chain commands; send output to a file.

| Syntax | What it does |
|--------|----------------|
| `cmd1 \| cmd2` | Pipe stdout of `cmd1` into stdin of `cmd2` |
| `cmd > file` | Overwrite `file` with stdout |
| `cmd >> file` | Append stdout to `file` |

**Do:** Count variant rows with `PASS` in the filter column: `grep PASS ../data/variants.tsv | wc -l`, then save those lines to `out/friday_pass.txt` (create `out/` with `mkdir -p out` first). (FASTQ read names are different from VCF `FILTER`; this uses a tiny TSV that looks like variant summary output.)

---

## Saturday — Mini challenge

See `CHALLENGE.md` in this folder. Try it without peeking at `SOLUTIONS.md` first.

---

## Sunday — Rest / read

Skim your book Chapter 3 intro. Optional: read `SOLUTIONS.md` and re-run commands until muscle memory sticks.
