# Python Backend Roadmap

The technical track behind this log: from Python core to a production backend with real users.
Each phase ends at a **gate**. I move on when the gate is passed; if a gate takes longer, the dates move, the order does not.

| Phase | Focus | Deadline | Status |
|-------|-------|----------|--------|
| 1 | Python core | Jan 11, 2027 | 🟡 In progress |
| 2 | Backend basics, apply-ready | Mar 14, 2027 | ⚪ Not started |
| 3 | Production skills | Jul 31, 2027 | ⚪ Not started |
| 4 | Professional depth | Mar 2028 | ⚪ Not started |

Daily progress is logged in [README.md](README.md#-log).

---

## Phase 1 · Python core

**Deadline:** Jan 11, 2027

Professional-quality Python: tested, typed, linted and shipped on GitHub, plus the computer-science basics most self-taught developers skip.

### Gate

**Python**
- [ ] Write a 200-line program from a written spec, in one day, from a blank file, without a tutorial or AI help
- [ ] Explain out loud, with an example each: mutability and references, scope, exceptions, classes and dunder methods, iterators and generators, decorators, context managers, comprehensions, and why a dictionary lookup is fast
- [ ] Every CS50P problem set and the final project submitted

**Code quality**
- [ ] Both projects pass ruff and mypy, have pytest tests for their core logic, and run them in GitHub Actions on every push
- [ ] Find a bug with the debugger instead of print statements

**Computer science**
- [ ] Explain the Big-O cost of appending to a list, searching a list, looking up a dictionary key, sorting
- [ ] Implement binary search, a stack, a queue and a hash map from scratch, with tests
- [ ] Solve 20 easy algorithm problems in Python, the last 5 within 20 minutes each

**Tools**
- [ ] Linux terminal: navigation, pipes and redirection, grep and find, permissions, processes, environment variables, ssh, and a 20-line bash script
- [ ] Git: branches, merges, a resolved merge conflict, pull requests on my own repos, clear commit messages

### Checklist

The tracks run in parallel; within a track, work top to bottom.

**🐍 Python** (2 / 11)
- [x] CS50P lectures 0–3 *(Dec 12–15)*
- [ ] CS50P problem sets 0–3
- [ ] CS50P lectures 4–5 (libraries, unit tests) and their problem sets *(lectures done Dec 19–21; problem sets left)*
- [ ] CS50P lectures 6–7 (file I/O, regular expressions) and their problem sets
- [ ] CS50P lecture 8 (OOP) and its problem set
- [ ] CS50P lecture 9 and its problem set
- [x] *Python Distilled*, chapters 1–3 *(Dec 15)*
- [ ] *Python Distilled*, chapters 4–5 (objects and protocols, functions)
- [ ] *Python Distilled*, chapter 7 (classes): dunder methods, properties, dataclasses
- [ ] *Python Distilled*: generators, decorators, context managers
- [ ] *Python Distilled*, chapter 8 (modules and packages): Project 2 installable with `pyproject.toml`

**🐧 Git and Linux** (4 / 9)
- [x] Missing Semester: the shell
- [x] *Pro Git*, chapters 1–2 *(Dec 15)*
- [x] Learn Git Branching: introduction sequence *(Dec 19)*
- [ ] *Pro Git*, chapter 3 (branching), and Learn Git Branching "Ramping Up". From then on, every feature gets its own branch and a pull request *(Pro Git ch. 3 done Dec 21; "Ramping Up" left)*
- [ ] Missing Semester: version control
- [x] Missing Semester: command-line environment
- [ ] Missing Semester: data wrangling
- [ ] Linux: permissions, processes, environment variables, ssh into a small cloud machine
- [ ] A 20-line bash script that lists every repo on my machine with uncommitted changes

**🧪 Testing and tooling** (1 / 4)
- [x] Missing Semester: debugging and profiling
- [ ] Okken, *Python Testing with pytest*, chapters 1–4
- [ ] ruff, mypy and pre-commit in Project 1; GitHub Actions runs them and the tests on every push
- [ ] Fix one real bug with the debugger

**🧮 Computer science** (0 / 5)
- [ ] *Grokking Algorithms*: binary search and Big-O, arrays and linked lists, recursion, quicksort
- [ ] Data-structures repo: binary search, stack, queue, linked list, each with tests and Big-O in the README
- [ ] *Grokking Algorithms*: hash tables and breadth-first search
- [ ] Own hash map in the data-structures repo
- [ ] 20 easy algorithm problems, the last 5 within 20 minutes each (0 / 20)

**🌐 HTTP** (0 / 2)
- [ ] HTTP basics: methods, status codes, headers, JSON (MDN)
- [ ] The requests library

**🛠️ Projects** (0 / 5)
- [ ] Project 1: repo, README skeleton, first command working
- [ ] Project 1: core features, with a test next to every function
- [ ] Project 1 v1.0: tagged release, README with a screenshot
- [ ] Project 2: core features
- [ ] Project 2 v1.0: tests with mocked HTTP, CI, README; submitted as CS50P final project

**📚 Practice and reading** (2 / 6)
- [x] 3 Exercism Python exercises *(Dec 15)*
- [x] 3 more Exercism Python exercises *(Dec 19)*
- [ ] *The Pragmatic Programmer*, chapter 1
- [ ] *The Pragmatic Programmer*, chapter 2
- [ ] *The Pragmatic Programmer*, chapter 3
- [ ] *The Pragmatic Programmer*, chapter 4

**🚪 Gate prep** (0 / 3)
- [ ] Gate test: one day, one spec, one blank file
- [ ] Self-review against the gate list
- [ ] Install PostgreSQL and Docker for Phase 2

### Projects

**Project 1 · Personal-finance CLI**. Becomes the Phase 2 FastAPI + PostgreSQL backend.
- Add, edit, delete and list expenses and income (category, amount, date, note); monthly summary by category; budget warnings; bank CSV import and CSV export
- JSON storage first, SQLite if ahead; argparse or Typer with `--help` on every command
- Money stored as `Decimal`, never `float`, with the reason in the README
- `src/` layout, `pyproject.toml`, type hints, ruff + mypy clean, pytest with coverage, GitHub Actions, tagged v1.0

**Project 2 · Working-student job-market analyzer** (CS50P final project)
- Fetch postings from the Arbeitnow API with pagination, timeouts, retries and polite delays; cache responses on disk
- Count skills with regular expressions, without false hits ("Go-Live" is not Go); report top skills, share of English postings, top cities as Markdown or CSV
- Flags for keyword, city, pages and output format
- Same standard as Project 1, plus mocked HTTP in tests, logging instead of print, settings from environment variables

### Stretch (only when the checklist is on track)
1. A tiny HTTP server from raw sockets: parse a request, route two paths, return JSON
2. Project 1 on SQLite with hand-written SQL
3. Advent of Code in Python
4. Exercism mentor feedback on 5 solutions
5. *Fluent Python*, chapters 1–3
6. First open-source pull request
7. Editor fluency (Vim motions or editor shortcuts)

---

## Phase 2 · Backend basics, apply-ready

**Deadline:** Mar 14, 2027

- **Learn:** SQL and PostgreSQL; HTTP and REST; FastAPI with Pydantic; SQLAlchemy and migrations; pytest; Docker and Docker Compose; GitHub Actions; deploying to a cloud host
- **Build:** Project 3, a REST API with login, PostgreSQL, tests and CI, running in Docker at a public URL
- **Resources:** *Learning SQL* (Beaulieu); PostgreSQL tutorial; [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/); TestDriven.io FastAPI + Docker + TDD; Docker getting-started guide

### Gate: junior-ready checklist
- [ ] A REST API with FastAPI from a blank folder, no tutorial: CRUD, input validation, login
- [ ] PostgreSQL tables designed myself; joins, grouping and filters written by hand
- [ ] API tested with pytest, tests run in GitHub Actions on every push
- [ ] App and database run with Docker Compose, deployed to a public URL
- [ ] Git with branches and pull requests; README explains how to run the project
- [ ] Easy list/dict/string problems solved in Python within 20 minutes
- [ ] Explain the project in English in 3 minutes: what it does, why each tool, what I'd improve

## Phase 3 · Production skills

**Deadline:** Jul 31, 2027

- **Learn:** authentication (OAuth2, JWT) and permissions; async Python; caching with Redis; background tasks with a task queue; logging and monitoring; database indexes and transactions; clean architecture; data structures and algorithms, 3–4 problems a week
- **Build:** Project 4, a product that solves a real problem for real users, run like production: monitoring, backups, bug reports
- **Gate:** Project 4 live with real users
- **Resources:** [*Architecture Patterns with Python*](https://www.cosmicpython.com/); *Fluent Python*; NeetCode 150

## Phase 4 · Professional depth

**Deadline:** Mar 2028

- **Learn:** AWS (deployment, storage, queues, permissions); Kubernetes basics; system design; contributing to open source
- **Build:** 2–3 merged pull requests in Python projects I use
- **Resources:** *System Design Interview* (Xu); AWS Certified Developer – Associate (optional)
