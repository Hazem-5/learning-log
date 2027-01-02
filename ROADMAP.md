# Roadmap

From Python core to software that real people use. Every phase ends at a **gate**. I move on when the gate is passed. If one takes longer, the dates move, the order doesn't.

What I do each day is in the [log](README.md#log). Dates as of January 2, 2027.

| Phase | Focus | Dates |
| --- | --- | --- |
| [1](#phase-1--python-core) | Python core | Nov 23, 2026 – Mar 7, 2027 |
| [2](#phase-2--backend-and-ai-engineering) | Backend and AI engineering | Mar 8 – Jun 13, 2027 |
| [3](#phase-3--production) | Production | Jun 14 – Nov 28, 2027 |
| [4](#phase-4--inside-a-company) | Inside a company | Dec 2027 – Jul 2028 |

## Phase 1 · Python core

Professional-quality Python: tested, typed, linted and shipped on GitHub, plus the computer-science basics.

### Week 1 · until Jan 3

- [x] Setup: WSL, VS Code, Git, SSH
- [x] CS50P lectures 0–3 and problem sets 0–3
- [ ] *Python Distilled*, chapters 1–3
- [ ] Missing Semester: the shell; shell tools and scripting
- [ ] *Pro Git*, chapters 1–2, and Learn Git Branching: introduction
- [ ] 3 Exercism exercises (1 done)

### Week 2 · Jan 4 – 10

- [ ] CS50P lectures 4–5 (libraries, unit tests) and their problem sets
- [ ] *Pro Git*, chapter 3 (branching), and Learn Git Branching: Ramping Up
- [ ] Missing Semester: version control
- [ ] CV, LinkedIn and GitHub profile
- [ ] Project 1: repo, README skeleton, first command working

### Week 3 · Jan 11 – 17

- [ ] CS50P lectures 6–7 (files, regular expressions) and their problem sets
- [ ] *Python Distilled*, chapters 4–5
- [ ] Missing Semester: the command-line environment
- [ ] Linux: permissions, processes, environment variables, ssh
- [ ] Project 1: core features, with a test next to every function

### Week 4 · Jan 18 – 24

- [ ] CS50P lecture 8 (classes) and its problem set
- [ ] *Python Distilled*, chapter 7
- [ ] *Python Testing with pytest*, chapters 1–4
- [ ] Missing Semester: debugging; one real bug fixed with the debugger
- [ ] Project 1: ruff, mypy, pre-commit and GitHub Actions
- [ ] **Project 1 v1.0 shipped**

### Week 5 · Jan 25 – 31

- [ ] CS50P lecture 9 and its problem set
- [ ] *Python Distilled*: generators, decorators, context managers
- [ ] *Grokking Algorithms*: Big-O, arrays and linked lists, recursion, quicksort
- [ ] Data-structures repo: binary search, stack, queue, linked list, with tests
- [ ] *The Pragmatic Programmer*, chapter 1
- [ ] 5 algorithm problems
- [ ] Blog post about Project 1

### Light weeks · Feb 1 – 14

Only small tasks here.

- [ ] 3 Exercism exercises
- [ ] Missing Semester: data wrangling
- [ ] A 20-line bash script that lists every repo with uncommitted changes
- [ ] 3 algorithm problems
- [ ] *The Pragmatic Programmer*, chapters 2–4

### Week 6 · Feb 15 – 21

- [ ] HTTP basics and the requests library
- [ ] *Python Distilled*, chapter 8 (modules and packages)
- [ ] Project 2: core features

### Week 7 · Feb 22 – 28

- [ ] *Grokking Algorithms*: hash tables and breadth-first search
- [ ] My own hash map, with tests
- [ ] 7 algorithm problems
- [ ] PostgreSQL and Docker installed
- [ ] **Project 2 v1.0 shipped** and submitted as my CS50P final project

### Finish week · Mar 1 – 7

- [ ] The last 5 of 20 algorithm problems
- [ ] Gate test on March 6
- [ ] Self-review: explain every concept out loud

### Gate · March 7

- [ ] Write a 200-line program from a written spec, in one day, from a blank file, without a tutorial or AI
- [ ] Explain with examples: mutability, scope, exceptions, classes, iterators and generators, decorators, context managers, comprehensions, and why a dictionary lookup is fast
- [ ] Every CS50P problem set and the final project submitted
- [ ] Both projects pass ruff and mypy, and their tests run in GitHub Actions on every push
- [ ] Binary search, stack, queue and hash map written from scratch, with tests
- [ ] 20 easy algorithm problems, the last 5 within 20 minutes each
- [ ] Comfortable in the Linux terminal, and with Git branches, merge conflicts and pull requests

## Phase 2 · Backend and AI engineering

**Build:** a job finder for international students, live and used by real people.

- **Learn:** SQL and PostgreSQL, FastAPI, Docker, running a Linux server, directing an AI coding agent, measuring an AI feature
- [ ] One API endpoint rewritten from memory in 45 minutes
- [ ] Product live, with a tested backup (May 2)
- [ ] Public table that shows how accurate the AI feature is (May 23)
- [ ] **Gate:** 10 users in one week (June 13)

## Phase 3 · Production

**Build:** grow the job finder to 100 users a month and keep it running.

- **Learn:** Linux and networking in depth, logs, metrics and alerts, Terraform, Redis, database transactions and indexes, API security, Kubernetes basics
- [ ] Find a hidden fault in 20 minutes, without AI
- [ ] Rebuild the whole system from code in under 30 minutes
- [ ] Security review of my own app
- [ ] 3 months of published uptime and 3 incident reports
- [ ] **Gate:** all boxes ticked (November 28), and a software working-student job by the end of 2027

## Phase 4 · Inside a company

- **Learn:** the cloud my employer uses, system design, finding my way in a large codebase, enough TypeScript and React to review code
- [ ] Own one system at work
- [ ] 2–3 merged pull requests in open-source projects
- [ ] **Gate:** 6 months in the job
