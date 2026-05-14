# Week 1 Saturday — Mini challenge

All commands run from:

```bash
cd /Users/ParmiJano/Desktop/aDNA/week-01/practice
```

## Tasks

1. Create `challenge/results` with one command (`mkdir -p`).
2. Copy `../data/sample_reads.txt` into `challenge/results/reads.txt`.
3. Count how many lines contain the letter `A` (any case). Write that single number to `challenge/results/a_count.txt` using a pipe and `>` (hint: `grep -i` and `wc`).
4. List the **last 3 lines** of `../data/variants.tsv` and append them to `challenge/results/last_variants.txt` (hint: `tail` and `>>`).
5. Find every file under `practice/` (from `practice` downward) named exactly `reads.txt` and redirect the paths to `challenge/results/find_reads_paths.txt`.

Check your work: open the three files in `challenge/results/` and compare with `SOLUTIONS.md`.
