# MOJ — an online judge built in bash

**[moj.naquadah.com.br](https://moj.naquadah.com.br)** · a competitive-programming judge
where *everything is bash + files* — no database, no broker, no ORM.

MOJ runs contests, training, and problem authoring on a stack of bash scripts, `jq`, and
plain files. This organization holds its independent repositories. All of them are free
software under the **GNU GPL version 2** (GPL-2.0-only).

## What makes it different

- **Bash + files, all the way down** — no DB and no message broker; async work flows through
  a file spool with `inotifywait` + `flock`.
- **API-first** — a single `router.sh` front-controller maps `/a/b/c` to `handlers/a/b/c.sh`,
  with a consistent JSON envelope and the right HTTP status every time. Access is enforced in
  the API, never only in the UI.
- **Pull-based judging** — judge machines heartbeat the API, claim a job, download the problem
  package on demand, run it in a `bubblewrap` sandbox, calibrate the time limit on first sight,
  and report back. No master, no push. One machine can run several judging slots.
- **No-build frontend** — vanilla ES modules served static (CodeMirror 6 vendored, assets
  offline) so a contest can run on an isolated LAN. The interface is in Portuguese, English
  and Spanish.
- **Per-user store** — every account lives in `contests/<id>/users/<login>/`; there is no
  global `passwd`, and renaming a user is just `mv`.
- **Fast paths without a second source of truth** — the hottest read routes can be served by a
  read-only Python FastCGI worker that serves only what bash already wrote (anything else falls
  back to bash), and by persistent pre-loaded bash workers.

## What it runs

- **Contests** — ICPC and OBI scoring, scoreboard freeze and reveal ceremony, clarifications,
  manual verdict review, balloons and printing for the staff, contest documents (problem set,
  info sheet, editorial), warm-up rounds, a webcast feed for an external scoreboard display.
- **Training** — a public problem archive, virtual participation in past contests, problem
  statistics.
- **Problem authoring** — web editor and CLI, problems grouped by organization and collection,
  statements in pt/en/es, special checkers (testlib), interactive problems, function-only
  submissions, scoring by subtasks, parallel (OpenMP/MPI) problems, and import/export of the
  ICPC/Kattis problem package format.
- **17 languages** — C, C++, Java, Kotlin, Python (PyPy), Go, Rust, Haskell, OCaml, C#,
  JavaScript, Pascal, Prolog, bash, APL, RISC-V and MIPS (SPIM) assembly. A problem can also bring
  its own language.

## Repositories

| Repo | Role |
|---|---|
| [**cdmoj**](https://github.com/cd-moj/cdmoj) | The web platform: bash API under nginx + fcgiwrap (`server/`) + no-build ESM frontend (`web/`) + docs. The web host. |
| [**mojtools**](https://github.com/cd-moj/mojtools) | Judging + statements: `bubblewrap` sandbox, `build-and-test.sh` (judge one solution against a package), time-limit calibration, statement renderer/validator, per-language runners, Kattis converters. |
| [**cdjudge**](https://github.com/cd-moj/cdjudge) | The pull agent that runs on judge machines — heartbeats the API, pulls jobs, keeps a package cache. |
| [**moj-cli**](https://github.com/cd-moj/moj-cli) | Four command-line tools: `moj` (problem authoring, keyless — login only, mirrors the web editor), `moj-contest` (contest management), `moj-comp` (competitor, with signed offline submissions) and `moj-judges` (judge machines). |

## Using MOJ

- **Use the public instance.** Create problems and contests at
  [moj.naquadah.com.br](https://moj.naquadah.com.br); students submit there.
- **Run your own instance.** You need the three server-side repos: `cdmoj` (see
  [`docs/DEPLOY.md`](https://github.com/cd-moj/cdmoj/blob/master/docs/DEPLOY.md)), `cdjudge` and
  `mojtools` on each judge machine.
- **Use only the judging engine.** `mojtools/build-and-test.sh <lang> <solution> <package>`
  judges one solution in the sandbox and writes a structured result (`report.env`) and an HTML
  report. See the [`mojtools` README](https://github.com/cd-moj/mojtools/blob/master/README.md)
  and [`SANDBOX.md`](https://github.com/cd-moj/mojtools/blob/master/SANDBOX.md).

## Documentation

- User manuals in pt/en/es: [moj.naquadah.com.br/docs](https://moj.naquadah.com.br/docs/).
- API reference (OpenAPI): [moj.naquadah.com.br/api](https://moj.naquadah.com.br/api/).
- Problem package format:
  [`docs/en/PACOTE.md`](https://github.com/cd-moj/cdmoj/blob/master/docs/en/PACOTE.md).
- Architecture: [`cdmoj/docs/OVERVIEW.md`](https://github.com/cd-moj/cdmoj/blob/master/docs/OVERVIEW.md);
  the path of a submission: [`FLOW.md`](https://github.com/cd-moj/cdmoj/blob/master/docs/FLOW.md).
  The technical docs are in Portuguese.
- Contributing: pull requests follow
  [`cdmoj/docs/PULL-REQUESTS.md`](https://github.com/cd-moj/cdmoj/blob/master/docs/PULL-REQUESTS.md).

## License

All repositories are licensed under the GNU General Public License, version 2
(GPL-2.0-only). Each repository has the full text in its `LICENSE` file.

<sub>Stack: bash · jq · nginx · fcgiwrap · systemd · inotifywait · flock · podman · vanilla ESM · bubblewrap</sub>
