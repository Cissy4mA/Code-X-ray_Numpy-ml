# Collaboration & Contribution Guide (Code X-Ray group project)

## 1. Member Contributions

### Xiang Xinyue
**GitHub:** [@Cissy4mA](https://github.com/Cissy4mA)

**Undergraduate Major:** Mathematics and Applied Mathematics

**Contributions:** Defined the overall theme of the project and imported and stored the numpy-ml codebase into a local XAMPP MySQL database; based on semantic encoding and fusion strategies, designed a two-stage retrieval architecture of "first selecting a module, then retrieving algorithm classes within that module," ensuring the retrieval accuracy of the entire system.

As the repository admin, maintained the GitHub repository and the main branch, reviewing and merging feature branches submitted by group members to ensure the normal operation of main and the stability of the repository.

### Lei Yueming
**GitHub:** [@Asa-67](https://github.com/Asa-67)

**Undergraduate Major:** Data Science and Big Data Technology

**Contributions:** Optimized Math Card math-principle displays, Learning Path navigation, similar-algorithm recommendations, Call Graph visualizations, and algorithm comparison. Developed source-based complexity analysis, heuristically estimating time and space from loops, nesting, and operations, plus an interactive Quiz with question generation, answer display, reset, and fixed stale content when switching algorithms.

Handled frontend optimization, testing, interaction fixes, version integration, and GitHub Pull Request submissions.

### Chen Hanqing
**GitHub:** [@tianweimengjianganlingrong-hub](https://github.com/tianweimengjianganlingrong-hub)

**Undergraduate Major:** Statistics

**Contributions:** Built the evaluation benchmark and code, covering conventional naming, algorithm synonyms, long-tail queries, and out-of-domain negatives, with automated Hit@K, MRR, and millisecond-latency metrics. Tuned hybrid retrieval weights (optimal 0.2/0.8), compared routing fusion strategies (RRF vs. Lexical vs. Dense), and validated a two-stage cascade against global retrieval, raising Hit@3 by 25 points to 100%.

Wrote core chapters on database modeling, dual-channel vectorization and RRF fusion, produced figures, and polished formulas and academic language.

### Xia Qiansi
**GitHub:** [@qiansixia-dotcom](https://github.com/qiansixia-dotcom)

**Undergraduate Major:** Journalism and Communication

**Contributions:** Responsible for the front-end design and implementation of the Code-X-Ray website, translating the project's functional and information presentation requirements into a clear and intuitive web interface.

Designed page layouts, visual styles, and user interactions to improve usability and presentation; also filmed the project demonstration video, showcasing the system's main features and workflow through practical demonstrations to help audiences understand the project's design rationale and practical value.

### Wang Baixin
**GitHub:** [@w8xhenry](https://github.com/w8xhenry)

**Undergraduate Major:** Big Data Management and Application

**Contributions:** Designed and implemented the learning module, which organises the retrieved algorithms into a structured learning path and tracks reading progress for each algorithm; developed the visualisation of retrieval results as relevance-scaled semantic bubbles, making the relation between a query and the returned code immediately readable. Refined the system interface and delivered the work through feature branches and pull requests.

### Suo Jingjing
**GitHub:** [@SuoJingjing](https://github.com/SuoJingjing)

**Undergraduate Major:** Mathematics and Applied Mathematics

**Contributions:** Integrated section drafts provided by teammates into the project report (overview, introduction, system architecture, retrieval design, LearnV3, development and testing, limitations, and conclusion).

---

This repo is **Cissy4mA/Code-X-ray_Numpy-ml**; `main` is a protected branch. **Nobody should push directly to main**. Always follow "create branch -> edit your files -> open PR -> lead merges".

## 2. Standard Development Flow

```bash
# 1. Clone the main repo (option A) or your own fork (option B)
git clone https://github.com/Cissy4mA/Code-X-ray_Numpy-ml.git
cd Code-X-ray_Numpy-ml

# 2. Sync the latest main
git checkout main && git pull origin main

# 3. Create a branch for your assigned role (naming in section 3)
git checkout -b feat/<assigned-role>

# 4. Run locally (the first run imports data from numpy-ml automatically, no DB setup needed)
cp .env.example .env
bash scripts/deploy.sh

# 5. Only edit the files you are responsible for, then commit
git add <changed-files>
git commit -m "feat: <role> <what-you-did>"
git push origin feat/<assigned-role>

# 6. Open a PR to main on GitHub and wait for the lead to review and merge
```

---

## 3. Branch and File Ownership per Member (ensures conflict-free merges)

| Role | Branch | Only edit these files |
|------|--------|----------------------|
| Retrieval accuracy | `feat/retrieval` | `backend/retrieval.py`, `embed()` in `backend/parser.py` |
| Learning module | `feat/learn` | `backend/learn.py`, `data/learn_content.json` |
| Retrieval evaluation & tests | `feat/eval-test` | `tests/eval_test.py` |
| Page design & styling | `feat/frontend-style` | `frontend/index.html` (visual/layout sections) |
| Retrieval result visualization | `feat/frontend-search` | `frontend/index.html` (Search page sections) |
| Learning module visualization | `feat/frontend-learn` | `frontend/index.html` (Learn page sections) |
| Coordination / integration (lead) | `feat/main` | `backend/app.py`, `backend/db.py`, `README.md`, etc. |

**Golden rule: only touch the files assigned to you in the table above.** The integration layer `app.py` / `db.py` / `parser.py` / `index_pipeline.py` is maintained by the coordinator/agent; members should not edit them, or merges will definitely conflict.

---

## 4. Database Does Not Need to Be Shared (Important)

The data is derived from the public repo `numpy-ml`, not proprietary. After cloning, `bash scripts/deploy.sh` automatically runs `index_repo()` to import from numpy-ml, and the result is **byte-for-byte identical** to the lead's local DB (all cleaning rules are hard-coded).

- Do not export / upload `data/code_x_ray.sql` (excluded by `.gitignore`).
- Do not try to send your local database to others.

---

## 5. Conflict Warning: Frontend Is a Single File

`frontend/index.html` is currently a **single file**. Although the three frontend members claim different sections, editing the same file can still conflict. Avoidance measures (by priority):

1. **Run `git pull origin main` before editing** to get the latest, and **open a PR promptly** after editing to shorten the concurrency window.
2. Try to have one person make changes to the same section, and merge PRs at staggered times.
3. Long-term: split `index.html` by page into `index.html` (shell) + `search.html` + `learn.html`, with each frontend member owning a separate file.

The backend is already split into separate `.py` files per person, so it rarely conflicts; only the frontend needs this reminder.

---

## 6. PR Conventions

- One PR does **one role** only; do not mix edits to multiple files.
- PR title: `feat: <role> <one-line description>`.
- PR description must state: what changed and how to verify locally (e.g. which endpoint/page to visit after `bash scripts/run.sh`).
- Merge after the lead approves; use **Squash and merge** to keep the main history clean.

---

## 7. Lead Local Verification and Merge

After a member opens a PR, the lead runs the branch locally to see the real effect and only merges after confirming it works. For local verification, the agent deploys directly on the machine and the effect can be viewed by opening `localhost` in the browser.

**Prerequisite**: **MySQL must be running locally** (click Start in the XAMPP GUI; GUI startup usually bypasses leftover-pid permission issues). Without MySQL, the backend cannot run or import from numpy-ml.

**Verification steps (the lead can simply tell the agent one line, e.g. "please verify the feat/learn branch"):**
```bash
cd Code-X-ray_Numpy-ml
git fetch origin
git checkout feat/<role>          # switch to the member branch
cp .env.example .env              # if not set up yet
bash scripts/deploy.sh            # auto-create DB + import from numpy-ml + start
# open http://127.0.0.1:8000 in the browser to see the effect
```

**Important: do not overwrite the existing stable service.** Use a different port when verifying a branch (e.g. `uvicorn backend.app:app --port 8001`); do not touch the main service running on port 8000, so a crash in the branch under test cannot bring down the running system.

**After confirming OK, merge:**
- On the GitHub PR page click Merge (Squash and merge); or locally `git checkout main && git merge feat/<role> && git push`; both merge into main and everyone sees it.
- If verification fails: comment on the PR to request changes; have the member fix and re-open, do not merge.

---

## 8. Maintainer's Notes on Team Members (internal)

*Added by the repository maintainer (Xiang Xinyue). These are candid working observations from the lead, not award citations.*

**Lei Yueming** - The fastest to respond and the most reliable at delivering on time, with consistently high quality. A large share of the learning-module ideas - the comparison view, the complexity analysis, the quiz design - came from him rather than from a spec handed down. Hand-offs with other members went smoothly, and both his working ability and his communication were solid. Together with Xia Qiansi, he was the most proactive and idea-driven member from the very start.

**Xia Qiansi** - Also strong. She responded to everything in time and owned the frontend, which turned out well; she rarely needed to be chased. Along with Lei Yueming, she was one of the two most proactive, idea-driven people at the start of the project. She had little to show early on, and that was fair enough - she owned the frontend, so she could not really start until everyone else had finished their parts. When I told her we were nearly done and she could start looking into it, she put together a first version. I was worried she might run out of time, so I told her to go ahead and begin - and she moved faster than I actually expected. That says a lot for her learning ability, and the result looked good too. She also communicated promptly and asked the group for opinions: nobody else replied except me, but she still worked from my requirements and revised accordingly.

**Chen Hanqing** - The person I communicated with most in this project, because he handled testing and the paper. On testing I had to go back and forth with him constantly: he ran the results and reported them back so we could align. On the paper he wrote his own part and also helped polish mine. He was responsible - whenever I pointed out something to fix, he fixed it as asked and checked it again; there was no sense of going through the motions, and everything that should be done was done. He never haggled over doing a bit more or a bit less. To be fair, I was not satisfied with his early test code - we argued back and forth for quite a while, because the test code he wrote diverged from my development logic. But overall he gave his best and cooperated well.

**Wang Baixin** - Weak. He did little on the backend feature-design side; most of it had already been finished by Lei Yueming, and he did not change much, so his workload was low. He needed someone to watch him and push him one step at a time - otherwise he would not move. In one week he said he could not finish his weekly task because of midterm revision, but who doesn't have midterms? That shows poor ability to handle several things in parallel. He would not communicate proactively unless someone prompted him. Overall his working ability was mediocre and everything needed someone chasing him. He never seemed to realize that he needed to finish development early so the frontend students would have enough time left.

**Suo Jingjing** - I have even less to say here. At the start she had no idea what she was supposed to do, and even after I assigned her a task she still did not know. She first said she wanted to do the backend, then could not do it and kept quiet about it - a whole week went by with zero output, she did not answer when I asked, and only admitted she could not manage after I warned her that her name would be left off the report. I told her to handle the paper instead. Then, when the paper stage required her to remind teammates to send their material, she could not even tell whether she was supposed to do the reminding or I was supposed to remind her to do it. She only started near the deadline, and what she produced was poor - she slapped together "a piece of shit" at the last minute. Everything had to be pointed out to her, and even after being reminded she still did it badly.
