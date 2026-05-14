# Week 1 — Solutions (Saturday challenge)

```bash
cd /Users/ParmiJano/Desktop/aDNA/week-01/practice

# 1
mkdir -p challenge/results

# 2
cp ../data/sample_reads.txt challenge/results/reads.txt

# 3 (number of matching lines)
grep -i A ../data/sample_reads.txt | wc -l > challenge/results/a_count.txt

# 4
tail -n 3 ../data/variants.tsv >> challenge/results/last_variants.txt

# 5
find . -name reads.txt > challenge/results/find_reads_paths.txt
```

Notes:

- Task 3 counts **lines** with at least one `A`. If you wanted **total A characters**, that would be a different exercise (`grep -o` or other tools).
- After task 2, `find` may list `./challenge/results/reads.txt`.
