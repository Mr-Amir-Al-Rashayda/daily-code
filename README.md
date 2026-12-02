<p align="center"><img src="assets/banner.svg" alt="Daily Signal — Amir Al-Rashayda" width="960"></p>

<p align="center"><strong>A living developer journal. Public APIs in, useful daily signals out.</strong></p>
<p align="center"><a href="digests/README.md">Daily issues</a> · <a href="plans/README.md">AI planning journal</a> · <a href="data/latest.json">Open data</a> · <a href="https://github.com/Mr-Amir-Al-Rashayda">My GitHub</a></p>

[Open today's full issue →](digests/2026/12/2026-12-02.md)

## AI next move

**Reviewed 2026-12-02 by local Codex · Proposed, not implemented**

### Make the backup transport send bytes, with a real socket test

**Project:** [cloud-backup-system](https://github.com/Mr-Amir-Al-Rashayda/cloud-backup-system) · **Estimated effort:** About 2-3 hours on Linux or WSL, including focused socket tests

Turn one foundational networking stub into a working, verifiable transport primitive. A reliable send-all function is reusable by both file transfers and protocol headers, and gives the backup project an honest first end-to-end byte-transfer demonstration.

**Why this next:** December 2 source review compared three current public projects, including the newly available ECG and delivery repositories in today's API snapshot. Backup head adf40a00b1c806972c8dbd28acc7284f3ba19749 still reports success without sending bytes, and its network test never opens a socket or invokes that function. The last seven plans are proposals, not evidence of implementation. ECG head 861ed0ecdc094d4c600f8c5afa84b80663bdb95a explicitly limits results to within-record evaluation; delivery head 7eddaf69f292814f17100530d603fa22bf3196a7 exposes single-seed SA/GA runs rather than a seed-sweep report. Both alternatives have credible scientific/reproducibility value, but a functioning send-all primitive is the narrower prerequisite with an immediate independently observable benefit at about 2-3 hours. Carry forward the unfinished task instead of implying that a new date completed it. No candidate-project tests or experiments ran in this source review. The December 2 API snapshot and original source collection timestamps are preserved. Both protected projects were excluded.

*Carried forward after reviewing the previous recommendation.*

**Implementation outline**

1. Implement only network\_send\_all against its existing header contract: advance through short writes, retry interrupted sends, and return an error on actual failure or a zero-progress send instead of looping forever or reporting success.
2. Define and document edge cases for zero-length input and invalid arguments. Choose a platform-appropriate SIGPIPE policy so sending to a disconnected peer returns an error instead of unexpectedly terminating the process; retain the project's stated Linux/macOS portability where supported.
3. Extend test\_network with an actual socketpair transfer and an independent receiver, comparing an exact binary payload including zero bytes. Drain large payloads concurrently so the test cannot deadlock on socket-buffer capacity.
4. Add focused short-write and EINTR coverage through a controlled test seam or equivalent deterministic technique, plus disconnected-peer and zero-length cases. Run the existing make test and CI workflow and document that other networking functions remain stubs.

**Acceptance checks**

- [ ] A local socketpair receiver obtains the exact payload and byte count for both a small binary buffer and a payload larger than normal socket-buffer capacity.
- [ ] Deterministic short writes and interrupted calls complete correctly without dropped or duplicated bytes; zero-progress and permanent errors terminate with the documented error result.
- [ ] A disconnected peer does not produce a false success or unexpected SIGPIPE process termination, and the zero-length case behaves as documented.
- [ ] Existing project tests still pass, the new transport tests actually exercise network\_send\_all, and documentation does not claim the remaining listener, receive, or connection stubs are complete.

**Evidence inspected**

- [Source 1](https://github.com/Mr-Amir-Al-Rashayda/cloud-backup-system/blob/adf40a00b1c806972c8dbd28acc7284f3ba19749/src/common/network.c): Read December 2 at the current public head: network\_send\_all discards its socket, data and count and returns zero unconditionally. This is explicitly marked as a stub.
- [Source 2](https://github.com/Mr-Amir-Al-Rashayda/cloud-backup-system/blob/adf40a00b1c806972c8dbd28acc7284f3ba19749/tests/test_network.c): Read December 2: test\_network initializes recv\_buf\_t and asserts empty state; it does not open sockets or call network\_send\_all.
- [Source 3](https://github.com/Mr-Amir-Al-Rashayda/cloud-backup-system/blob/adf40a00b1c806972c8dbd28acc7284f3ba19749/README.md): Read December 2: the README labels src as implementation skeletons and stubs and documents POSIX networking plus make test.
- [Source 4](https://github.com/Mr-Amir-Al-Rashayda/ecg-qrs-detector/blob/861ed0ecdc094d4c600f8c5afa84b80663bdb95a/README.md): Read December 2 at the current public head: the README reports record-100 and synthetic results, explicitly disclaims unseen-patient generalization, and says the record-100 experiments overlap.
- [Source 5](https://github.com/Mr-Amir-Al-Rashayda/ecg-qrs-detector/blob/861ed0ecdc094d4c600f8c5afa84b80663bdb95a/ecg_qrs/experiment.py): Read December 2: experiment slices one input into a training prefix and test suffix and fits a new NLMSDetector on that prefix, so the exported protocol is within-record contiguous holdout rather than a separate-record evaluation.
- [Source 6](https://github.com/Mr-Amir-Al-Rashayda/package-delivery-optimizer/blob/7eddaf69f292814f17100530d603fa22bf3196a7/README.md): Read December 2; the local reference was checked against public main with git ls-remote. The README documents seeded SA/GA comparisons and distinguishes complete assignments from partial schedules without claiming optimality.
- [Source 7](https://github.com/Mr-Amir-Al-Rashayda/package-delivery-optimizer/blob/7eddaf69f292814f17100530d603fa22bf3196a7/delivery_optimizer/__main__.py): Read December 2 at the verified public main commit: the CLI accepts one integer --seed and calls SA and/or GA once, exporting those individual results; it does not aggregate a seed sweep.

**Other ideas considered**

- **ecg-qrs-detector — Add a fixed-protocol evaluation across separate ECG records:** High research value: current README and experiment.py explicitly expose within-record validation only. A credible separate-record runner needs frozen training/scales, declared record choices, consistent annotation/guard policies and per-record plus aggregate counts; estimate 6-8 hours including data checks. This is a broader validation effort than repairing the bounded transport primitive, and no clinical or cross-patient improvement should be promised.
- **package-delivery-optimizer — Add completion-aware seed-sweep comparisons for SA and GA:** Useful reproducibility improvement at roughly 2-4 hours: the current CLI runs one seed. A batch report could summarize completion rate and objective/distance dispersion while keeping incomplete schedules separate. It improves assessment of working heuristics; the backup task instead converts an explicit success-only stub into real functionality with a precise independent receiver check.


## Project spotlight

### [cloud-backup-system](https://github.com/Mr-Amir-Al-Rashayda/cloud-backup-system)

C/POSIX client-server backup project with a modular networking, synchronization and transfer architecture. Implementation in progress.

**Stack:** C · **Stars:** 0

## One small portfolio improvement

Add a one-line description to [Data-Cleaning-and-Feature-Engineering-for-the-Titanic-Dataset-](https://github.com/Mr-Amir-Al-Rashayda/Data-Cleaning-and-Feature-Engineering-for-the-Titanic-Dataset-). Explain the problem it solves and its main technology. This is a suggestion; no changes were made to that project.

## Around the developer community

Top Hacker News stories at collection time. Community links, not endorsements.

- [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo) — 1157 points · [473 comments](https://news.ycombinator.com/item?id=50718402)
- [Can we stop with the vulnerability fear, uncertainty and doubt, please](https://shubs.io/can-we-stop-with-the-vulnerability-fear-uncertainty-and-doubt-please/) — 112 points · [58 comments](https://news.ycombinator.com/item?id=50723511)
- [Repository Is Maintained by the New Official Heretic Community](https://github.com/Vinay-Umrethe/heretic) — 52 points · [4 comments](https://news.ycombinator.com/item?id=50724245)
- [OpenMono: The open-source mono font](https://openmono.com/) — 26 points · [7 comments](https://news.ycombinator.com/item?id=50724381)
- [Advent of Code 2026](https://adventofcode.com/) — 430 points · [536 comments](https://news.ycombinator.com/item?id=50698717)

## Read & learn

Popular programming articles on DEV. Original articles stay with their authors.

- [The Third Cup: Where Do I Go From Here?](https://dev.to/thethirdcup/the-third-cup-where-do-i-go-from-here-2p3d) · 8 min read
- [A Practical Guide to Engineering with AI Agents](https://dev.to/javz/a-practical-guide-to-engineering-with-ai-agents-442j) · 6 min read
- [What broke when I turned the GIL off](https://dev.to/piergiuseppe/what-broke-when-i-turned-the-gil-off-5ao4) · 7 min read
- [AI Coding Tip 043 - Stop Speeding Up the Wrong Step](https://dev.to/mcsee/ai-coding-tip-043-stop-speeding-up-the-wrong-step-19fp) · 6 min read
- [The little-known way to code with AI agents: a factory, not a chat](https://dev.to/heinrichneb/i-code-with-ai-agents-like-a-production-line-im-aiming-for-10x-27p9) · 6 min read

## My public project mix

<img src="assets/languages.svg" alt="Public source repositories grouped by primary language, not code volume" width="960">

## Source freshness

| Source | Status | Last successful fetch (UTC) |
| :-- | :-- | :-- |
| github | live | 2026-12-02 04:27 UTC |
| hacker_news | live | 2026-12-02 04:27 UTC |
| dev | live | 2026-12-02 04:27 UTC |

## How it works

GitHub Actions runs daily at **07:17 UTC** (09:17 in Hebron during standard time; 10:17 during daylight time). Python collects public repository metadata, Hacker News stories, and DEV programming articles, then builds this README, accessible SVG graphics, a JSON snapshot, and a dated Markdown issue.

Updates contain real source data. An issue is generated at most once per date. Each API is fetched independently with timeouts and retries. If an API fails, its last successful snapshot is marked **cached**. If every API fails, the existing dashboard is preserved and the run fails visibly. GitHub may delay scheduled runs. The previous random commit batches have been replaced by one useful daily briefing.

### Run it yourself

```sh
python3 scripts/publish_daily.py
python3 -m unittest discover -s tests -v
```

Python 3.10+ and an IANA timezone database are required (included on GitHub's Ubuntu runner). Windows users may need `pip install tzdata`. No paid APIs or external API keys are required. The workflow uses its built-in token only for GitHub requests and pushing to this repository.

### Local AI planner

Local Codex reviews real project documentation and code, compares three possible tasks, and publishes one evidence-backed recommendation with an implementation outline and acceptance checks. It reads the planning journal before deciding, so an unfinished useful task can be carried forward instead of inventing a new one every day. Proposals are dated and never presented as completed work.

The AI review runs daily at **23:00 Asia/Hebron (11 PM)** through a local Codex scheduled task. **This computer must be awake and Codex running.** It uses the existing Codex session, with no separate model API key. The GitHub-hosted daily brief continues independently. If the local planner misses a run, the last proposal keeps its original review date. See [PLANNER.md](PLANNER.md) for the procedure and publication format.

**API references:** [GitHub](https://docs.github.com/en/rest/repos/repos), [Hacker News](https://github.com/HackerNews/API), [DEV / Forem](https://developers.forem.com/api).

**Controls:** Run the workflow manually from Actions; check its refresh option to rebuild today's issue after recovering an API. Disable the workflow there to stop updates. Other projects are only read; portfolio suggestions do not edit them. The original Python exercises remain in [examples/](examples/).
