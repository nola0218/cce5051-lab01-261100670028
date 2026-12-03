# Lab 01 · Advanced Git: Summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists any you missed.
- Paste REAL output from your terminal inside ```text blocks. Trim long output, but don't edit it.
- "What happened and why" must be in your own words: 2–5 sentences that explain, not describe.
-->

- **Name:** Nola Daisy Thomas
- **ID:** 261100670028
- **Repository:** https://github.com/nola0218/cce5051-lab01-261100670028.git  <!-- e.g. https://github.com/<user>/cce5051-lab01-<id> -->
- **Final commit:** 0b6089ac58bb2b89dd3275b6814c8b1a107f706c  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** git version 2.56.0  <!-- `git --version` on the lab machine -->

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<<<<<< HEAD
Lead: Ravi
||||||| b249f9c
Lead: TBD
=======
Lead: Asha
>>>>>>> feature/lead
Repo: cce5051
```

**What base / ours / theirs represented here:** 
Base: The original version from the common ancestor commit. It contained Lead: TBD.

Ours: The version in the current branch (main), where Ravi was assigned as the lead.

Theirs: The version in the incoming branch (feature/lead), where Asha was assigned as the lead.

Both branches modified the same line differently, so Git could not automatically decide which version to keep and reported a merge conflict.

**What `git merge --abort` restored and why it was safe:** 
git merge --abort cancelled the ongoing merge and restored the repository to its state before the merge started. It removed the conflict markers and returned the working tree and index to their pre-merge state. It was safe because there were no uncommitted changes before starting the merge, so no independent work was at risk of being lost.
The team agreed to use the following line:

Lead: Asha (co-lead: Ravi)


I manually edited team.md to include the agreed line and removed all conflict markers. I then used git add team.md to mark the conflict as resolved and git commit to complete the merge.

## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

```text
<<<<<<< HEAD
def total_value(items, discount_pct=0):
    """Return the total value of (price, qty) items after a percentage discount."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 - discount_pct) / 100, 2)
||||||| 4920ff2
def total_value(items):
    """Return the total value of (price, qty) items."""
    return sum(line_total(p, q) for p, q in items)
=======
def total_value(items, tax_pct=0):
    """Return the total value of (price, qty) items including sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 + tax_pct) / 100, 2)
>>>>>>> feature/tax
```

**My final `total_value`:**

```python
def total_value(items, discount_pct=0, tax_pct=0):
    """Return the inventory value after discount and sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)

    discounted_total = subtotal * (100 - discount_pct) / 100

    final_total = discounted_total * (100 + tax_pct) / 100

    return round(final_total, 2)
```

**Why side-picking would have been wrong for `config.ini`:** 
Side-picking would have caused data from one branch to be lost. The main
branch had currency = INR and low_stock_threshold = 5, while the feature/tax
branch had currency = EUR and low_stock_threshold = 3.

Choosing the entire main version would have discarded the updated stock
threshold of 3. Choosing the entire feature/tax version would have replaced
the required currency INR with EUR.

Therefore, I manually combined the required values by retaining
currency = INR from main and taking low_stock_threshold = 3 from
feature/tax.

**`git lg` after the merge and `./scripts/check.sh ex02`:**

```text
msis@worker:~/cce5051-lab01-sandbox/ex02-multi-conflict$ git lg
*   f8bd13b (HEAD -> main) Merge branch 'feature/tax'
|\  
| * a1b1c94 (feature/tax) Add sales tax support
* | 7991d1f Add percentage discount support
|/  
* 4920ff2 Initial inventory module


msis@worker:~/cce5051-lab01-sandbox/ex02-multi-conflict$ cd "$LAB"
./scripts/check.sh ex02
== ex02 · multi-file conflicts
  [PASS] main tip is a merge of feature/tax
  [PASS] no conflict markers on main
  [FAIL] no merge in progress and working tree clean
  [PASS] test_inventory.py passes
  [PASS] both test_discount and test_tax kept
  [PASS] discount AND tax both applied (100, -10%, +18% = 106.2)
  [PASS] config.ini: currency = INR (main) and threshold = 3 (tax team)
  [PASS] README keeps both the Discounts and Tax sections

Result: 7 passed, 1 failed  (git 2.56.0)

```

## Exercise 3 · Rebase with repeated conflicts

**Where the rebase stopped, and why commit B didn't:** TODO

**What *ours* / *theirs* meant at stop 1:** TODO

**`git range-diff main ORIG_HEAD HEAD`:**

```text
TODO
```

**Meaning of the `=` and `!` lines:** TODO

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | TODO |
| `--mixed` | TODO |
| `--hard` | TODO |

**Why the bug fix had to be a revert:** TODO

**Final `git lg`:**

```text
TODO
```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
TODO
```

**Recovery commands:**

```bash
TODO
```

**Why the deleted branch was still recoverable:** TODO

**One loss the reflog cannot recover:** TODO

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
TODO
```

**Before / after `git log --oneline main..` and the tree ids:**

```text
TODO
```

**Why equal tree ids matter:** TODO

**Part B: reflog line and command used:** TODO

**When I'd use `squash` instead of `fixup`:** TODO

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
TODO
```

**The `--force-with-lease` rejection message:**

```text
TODO
```

**What `--force` would have destroyed:** TODO

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
TODO
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | TODO | TODO |
| Rebase + fast-forward | TODO | TODO | TODO |
| Squash | TODO | TODO | TODO |

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
TODO
```

**Strategy I chose to integrate the agents' work, and why:** TODO

**Billing's wrong base: what goes wrong and how I fixed it:** TODO

**Final `git lg` of main:**

```text
TODO
```

## Evidence tasks

- **E1 merge commit (hash):** TODO
- **E2 pull request URL and merge button used:** TODO

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
TODO
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which
integration strategy would you recommend for feature branches, and why? What does the team give
up with your choice?

TODO

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one
situation where breaking it is acceptable, and what the team must do to make it safe.

TODO

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation
where even `--force-with-lease` can overwrite a colleague's work.

TODO

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one
repository. Why are worktrees a better fit than three clones? What new risk do they introduce,
and how would you manage it?

TODO

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What
questions do you ask first, and what will you try, in order?

TODO

---

## Declaration

- **AI assistance used:** <yes/no>  <!-- replace with yes or no -->
- **If yes, which tool and for what:** TODO  <!-- write "n/a" if no -->

I confirm that all command output above was produced in my own terminal, and the explanations are
my own.
