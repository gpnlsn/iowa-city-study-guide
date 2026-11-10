"""Generate the random A/B assignment list for the Study Iowa City headline test.

Run once, BEFORE any trials, and commit the resulting assignments.csv.
Usage: python generate_assignments.py
"""
import csv
import random

SEED = 20261109          # recorded in ab-test-plan.md; do not change after committing
N_PER_VERSION = 60       # 60 A + 60 B = 120 trials

random.seed(SEED)
assignments = ["A"] * N_PER_VERSION + ["B"] * N_PER_VERSION
random.shuffle(assignments)

with open("assignments.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["trial", "version"])
    for i, version in enumerate(assignments, start=1):
        writer.writerow([i, version])

print(f"Wrote assignments.csv: {assignments.count('A')} A, {assignments.count('B')} B")
