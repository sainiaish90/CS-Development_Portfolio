# CSE103: Computer Fundamentals & Career Pathways — Complete Lab Portfolio

**Student:** Aish Saini (`@sainiaish90`)  
**Roll No:** 2601201005  
**Programme:** BCA (AI & Data Science) — Semester 1 (Batch 2026–2029)  
**Institution:** K.R. Mangalam University, Gurugram, Haryana  

---

## Overview

This repository consolidates all practical lab work, scripts, algorithms, system analyses, and career-readiness deliverables completed across **Labs 1 through 4** of **CSE103 (Computer Fundamentals & Career Pathways)**. It spans foundational computing concepts, Linux shell scripting on Ubuntu (WSL2), Git/GitHub version control, REST API testing, and professional developer branding.

---

## Lab Modules & Deliverables

### Lab 1: Computing Fundamentals, Number Systems & Algorithms
* **Number Base Conversion (`1.2`):** Implemented a Python CLI utility (`D2B` / `B2D`) to convert decimal integers to binary strings and binary strings to base-10 integers.
* **File Systems & Storage Analysis (`1.4`):** Analysed Windows disk partitions (`C:`, `D:`, `E:`), folder properties (`storage_analysis/` containing `document/`, `media/`, and `image/`), file extensions, and hidden file attributes.
* **Algorithm Design & Flowcharts (`1.5`):** Designed flowcharts and step-by-step dry-run trace tables for:
  * Finding the largest of three numbers ($A$, $B$, $C$).
  * Primality testing using $\sqrt{N}$ optimization (tested on $N = 29$ and $N = 21$).
  * Iterative factorial calculation ($N!$, verified for $N = 5 \rightarrow 120$).
* **Compilation vs. Interpretation (`1.6`):** Comparative analysis of ahead-of-time compilation (C/C++ preprocessing, compiling, assembling, linking) versus runtime/bytecode interpretation (CPython bytecode and PVM).

---

### Lab 2: Linux Command Line & Bash Shell Scripting (`~/cse103_lab/LAB2`)
* **File & Directory Management (`2.1`):** Practised directory hierarchy creation (`mkdir -p`), navigation (`cd`, `pwd`), copying/moving/renaming (`cp`, `mv`), hidden files (`.hidden_config`), and recursive cleanup (`rm -r`, `rmdir`).
* **Text Processing & Data Pipelines (`2.2`):** Processed `students.txt` records using `cat`, `head`, `tail`, `wc`, `grep` (`-i`, `-c`, `-n`, `-v`, `-r`), `sort`, `cut`, `uniq`, `sed`, and `awk` (filtering scores $>80$ and computing class average `78`).
* **Core Shell Scripting (`2.4`):**
  * `script1_hello.sh` — Environment variables and formatted lab header output with system date.
  * `script2_loops.sh` — `for` and `while` loops for iteration, powers of 2 ($2^0$ to $2^4$), and even/odd classification (`1`–`10`).
  * `script3_functions.sh` — Modular `is_prime()` function accepting command-line arguments or defaulting to `2..15`.
* **Automation & System Monitoring (`2.5` & `2.6`):**
  * `script4_backup.sh` — Timestamped `.tar.gz` archival of `LAB2` with logging (`backup.log`) and retention rotation (keeping the latest 3 backups).
  * `script5_organizer.sh` — Automated file sorting into extension-based subdirectories (`pdf/`, `mp3/`, `csv/`, etc.).
  * `script6_sysreport.sh` — System health reporter extracting CPU model, RAM usage (`free -h`), disk partitions (`df -h`), top 5 CPU processes (`ps aux`), and system `uptime`.
* **Debugging & Defensive Scripting (`2.3` & `2.6`):** Diagnosed syntax/quoting/arithmetic bugs in `buggy_script.sh` using `bash -x`, produced `fixed_script.sh`, and built `defensive_script.sh` using `set -euo pipefail` with argument and file-existence validation.

---

### Lab 3: Git Version Control, Collaboration & REST APIs (`~/cse103_lab/LAB3/my_first_repo`)
* **Repository Initialization & Configuration (`3.1` & `3.3`):** Configured global Git identity (`AISH SAINI`, `2601201005@krmu.edu.in`), initialized `main` branch, created `.gitignore` (`__pycache__/`, `*.pyc`, `.env`), and linked remote `sainiaish90/cse103-lab-LAB3.git` via Personal Access Token authentication.
* **Atomic Commits & Documentation (`3.2`, `3.3`, `3.4`):** Followed Conventional Commits (`feat:`, `fix:`, `docs:`, `data:`, `merge:`) and authored `README.md`, `CHANGELOG.md`, and `MARKDOWN_GUIDE.md`.
* **Branching, Merge Conflicts & History Recovery (`3.5` & `3.6`):** Created `feature-branch`, simulated concurrent edits to `main.py`, resolved merge conflicts manually, and practised `git diff`, `git stash`, `git restore`, `git reset` (`--soft`, `--mixed`, `--hard`), and `git log --all --oneline --graph`.
* **REST API Interaction with `curl` & `jq` (`3.5` & `3.6`):** Queried JSONPlaceholder (`/users`, `/comments?postId=1`) and GitHub REST API (`/users/sainiaish90`), extracted structured fields with `jq` into `users.json`, and inspected HTTP status codes (`200`, `401`, `404`) and response headers (`curl -I`).

---

### Lab 4: Developer Branding, Career Readiness & Portfolio Deployment
* **GitHub & LinkedIn Developer Profiles (`4.1`):** Configured `@sainiaish90` with a custom profile repository (`sainiaish90/sainiaish90`), pinned key repositories, and aligned LinkedIn academic and project credentials.
* **ATS-Friendly Technical Resume (`4.2`):** Designed a single-column, one-page resume (`my_resume_v1.pdf`) and hosted it in `developer-portfolio`.
* **Repository Standardization (`4.3`):** Structured project directories into `src/`, `tests/`, and `docs/`, applied comprehensive `.gitignore` templates, and built the central `developer-portfolio` index repository.
* **Coding Platforms & Progress Tracking (`4.4`):** Earned the **HackerRank Python (Basic)** certificate (`sainiaish90`), practised **LeetCode** Easy problems (`aish_s05`), completed 88 steps on **freeCodeCamp** Responsive Web Design (`sainaish90`), and logged milestones in `PROGRESS.md`.
* **Six-Semester Learning Roadmap (`4.5`):** Mapped Year 1–3 coursework toward **Full-Stack Development & AI Engineering** in `LEARNING_ROADMAP.md`, including the capstone concept *AI-Powered Multi-Agent Code & System Reviewer*.
* **Live Portfolio Website (`4.6`):** Built and deployed a responsive dark-themed portfolio site (`index.html`) via GitHub Pages.

---

## Repository Structure

```text
cse103-lab-portfolio/
├── lab1-fundamentals/
│   ├── base_converter.py          # Decimal <-> Binary CLI converter (1.2)
│   ├── storage_analysis/          # File system & extension analysis (1.4)
│   ├── flowcharts_and_traces/     # Largest of 3, Prime, Factorial dry runs (1.5)
│   └── compilation_vs_interp.md   # C vs. Python execution study (1.6)
├── lab2-linux-shell/
│   ├── students.txt               # Sample dataset for grep/awk/sed pipelines
│   ├── script1_hello.sh           # Variables & formatted system output
│   ├── script2_loops.sh           # For/while loops & parity checks
│   ├── script3_functions.sh       # Prime checker function with CLI args
│   ├── script4_backup.sh          # Automated .tar.gz backup with log rotation
│   ├── script5_organizer.sh       # Extension-based file organizer
│   ├── script6_sysreport.sh       # CPU, memory, disk & process health report
│   ├── fixed_script.sh            # Debugged shell script
│   └── defensive_script.sh        # Strict mode (set -euo pipefail) script
├── lab3-git-and-apis/
│   ├── src/main.py                # Python entry script (branch/merge exercise)
│   ├── tests/test_main.py         # Unit test placeholder
│   ├── docs/setup.md              # Repository setup guide
│   ├── users.json                 # Sample REST API payload parsed via jq
│   ├── CHANGELOG.md               # Version release history
│   ├── MARKDOWN_GUIDE.md          # Markdown syntax reference
│   └── .gitignore                 # Python, venv, IDE & OS ignore rules
└── lab4-career-portfolio/
    ├── index.html                 # Live GitHub Pages portfolio website
    ├── my_resume_v1.pdf           # One-page ATS-compliant technical resume
    ├── PROGRESS.md                # Coding platform & certification tracker
    └── LEARNING_ROADMAP.md        # 6-semester Full-Stack & AI engineering plan
