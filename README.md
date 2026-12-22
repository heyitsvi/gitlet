# Gitlet

A version-control system built from scratch in Java, modelled on how Git works internally. It supports commits, branches, checkout, reset and three-way merge, using only the Java standard library.

I wrote it by hand in 2022: about 1,500 lines of Java and 13 commands.

![Gitlet running: commands in a terminal, with the commit graph and the .gitlet/ directory updating after each one](docs/gitlet-demo.gif)

The project emphasized software design, data structures and graph algorithms, along with the practical side of keeping state on disk and handling users' files safely.

## Contents

- [How it works](#how-it-works)
- [The hard parts](#the-hard-parts)
  - [Finding where two branches diverged](#finding-where-two-branches-diverged)
  - [Three-way merge](#three-way-merge)
  - [Keeping state between commands](#keeping-state-between-commands)
  - [Not losing the user's work](#not-losing-the-users-work)
- [Commands](#commands)
- [Try it](#try-it)
- [Known limitations](#known-limitations)
- [What I would do differently](#what-i-would-do-differently)
- [Specification and credits](#specification-and-credits)

## How it works

Every commit points to a snapshot of the project (a tree), and the tree points to the contents of each file (blobs).

```mermaid
graph LR
    HEAD --> master[Branch: master]
    master --> C2[Commit 2]
    C2 -->|parent| C1[Commit 1]
    C2 --> T2[Tree]
    C1 --> T1[Tree]
    T2 --> B2[Blob: a.txt, new]
    T2 --> B3[Blob: b.txt]
    T1 --> B1[Blob: a.txt, old]
    T1 --> B3
```

Each object is stored under the SHA-1 hash of its contents. As a result:

- **Unchanged files are stored once.** Both commits above share the same `b.txt`.
- **Commits identify their full history.** Changing an old commit would change the ID of every commit after it.
- **Branches are cheap.** A branch is just a small file containing a commit ID.

Everything lives in a `.gitlet` directory:

```text
.gitlet/
├── HEAD           the active branch
├── index          the staging area
├── refs/heads/    one file per branch
└── objects/       blobs, trees and commits
```

## The hard parts

### Finding where two branches diverged

To merge two branches, Gitlet first needs the last commit they share. That is easy when history is a straight line, but a merge commit has two parents, so history becomes a graph.

```mermaid
graph RL
    B --> A[A: initial]
    C --> B
    D --> B
    M[M: merge] --> C
    M --> D
    E[E: master] --> M
    F[F: other] --> D
```

Here the right answer is `D`, but following only the first parent of each commit from `master` would miss it and land on `B`. Gitlet builds the full graph, finds the ancestors that both branches share, and picks the closest one.

### Three-way merge

Suppose a file exists on one branch but not the other. Was it added on one side, or deleted on the other? The two branches alone can't tell you.

Gitlet answers this by comparing each file across three snapshots: the common ancestor and both branches. If only one side changed a file, that change wins. If both sides changed it differently, it is a conflict.

The difficulty is in the combinations. Each side can add, edit, delete or leave a file alone, and every outcome has to stay consistent across the working directory, the staging area and the new commit.

### Keeping state between commands

Each command runs as a separate process, so nothing stays in memory. Branches, staged changes and history are all rebuilt from disk every time, and saved again before the command exits.

### Not losing the user's work

`checkout`, `reset` and `merge` can overwrite or delete real files. Gitlet checks for untracked files first and stops if there are any, because it has no copy to restore them from.

## Commands

| Command | What it does |
| --- | --- |
| `init` | Create a repository |
| `add <file>` | Stage a file |
| `rm <file>` | Unstage a file, or stage its deletion |
| `commit <message>` | Save the staged changes |
| `status` | Show branches and staged changes |
| `log` | Show the current branch's history |
| `global-log` | Show every commit |
| `find <message>` | Find commits by message |
| `branch <name>` | Create a branch |
| `rm-branch <name>` | Delete a branch |
| `checkout <branch>` | Switch branches |
| `checkout [commit] -- <file>` | Restore a file |
| `reset <commit>` | Move the current branch to a commit |
| `merge <branch>` | Merge a branch into the current one |

## Try it

Requires JDK 11 or later.

```bash
git clone https://github.com/heyitsvi/gitlet.git
cd gitlet
javac gitlet/*.java
alias gitlet="java -cp $(pwd) gitlet.Main"

mkdir /tmp/demo && cd /tmp/demo
gitlet init
```

To run the integration tests (requires Python 3), from the repository root:

```bash
cd testing
CLASSPATH="$(pwd)/.." python3 tester.py samples/*.in student_tests/*.in
```

## Known limitations

- `status` leaves out the spec's optional sections for unstaged changes and untracked files.
- Subdirectories and remotes are not supported.

## What I would do differently

- **Use breadth-first search for the common ancestor.** The current version explores every path through the graph, which slows down as merges accumulate.
- **Load and save the staging area in one place.** A merge once committed the wrong version of a conflicted file because two parts of the code each saved their own copy of the index. The fix stages conflicts in the merge's own copy; a single owner would rule out that kind of bug.
- **Define a custom object format.** Java serialization ties stored data to the class definitions, so changing a class can make old repositories unreadable.

## Specification and credits

Gitlet follows [UC Berkeley's specification](https://sp21.datastructur.es/materials/proj/proj2/proj2), which describes what each command should do and leaves the design of the internals open. 
