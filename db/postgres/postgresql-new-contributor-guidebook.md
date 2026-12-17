---
title: "PostgreSQL new contributor guidebook"
source: "https://joeconway.com/posts/2026/12/postgresql-new-contributor-guidebook/"
author:
published: 2026-12-15
created: 2026-12-16
description: "How to report bugs, review and test patches, and write a first patch: a guide to the PostgreSQL community and its processes for motivated newcomers, including …"
tags:
  - "clippings"
---

> [!summary]
> A guide that takes newcomers to PostgreSQL development through three skills in order: reporting bugs, reviewing and testing patches, and writing a small first patch. It explains how the mailing-list and commitfest process works, how to set up a build and test environment, how to gather diagnostics, and how to read the C source without a C background. It ends with a 90-day learning path, a resource directory and a glossary.

**Contents**

## Who this guide is for

This guide takes a motivated newcomer from “I use PostgreSQL” to three concrete skills: reporting bugs that get fixed, reviewing and testing other people’s patches, and submitting a small patch of your own. It assumes you are comfortable with a command line, SQL and basic git. It does not assume you write C for a living; a later section covers how to read the source without that background.

The three skills form a ladder, and the order matters:

1. **Report.** A good bug report teaches you how the project thinks about versions, reproducibility and evidence.
2. **Review and test.** Reviewing is the fastest way to learn the code, the conventions and the people. The project is short of reviewers, so this is also where a newcomer is most useful on day one.
3. **Write.** By the time you have reviewed a handful of patches you will know what a committable patch looks like, and yours will need fewer rounds.

Each section ends with links to the primary sources. The wiki and the official documentation are the authority; where this guide and they disagree, trust them and the current mailing-list practice.

## How the community works

PostgreSQL has no owning company, no pull requests and no issue tracker. Work happens by email on public mailing lists, and a change goes in when a committer is convinced it is right and pushes it. The GitHub repository at `postgres/postgres` is a read-only mirror; patches sent there as pull requests are not reviewed.

### People and roles

| Role | What they do | Where to read more |
| --- | --- | --- |
| Contributor | Anyone who reports, tests, reviews, documents or writes code. There is no sign-up and no copyright assignment. | [Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ) |
| Committer | One of a few dozen people with push access. A committer is personally responsible for every change they push, including fixing it afterwards. | [Committers](https://wiki.postgresql.org/wiki/Committers) |
| Commitfest manager (CFM) | A volunteer who shepherds one commitfest: chases stale patches, nudges reviewers, answers process questions. | [Running a Commitfest](https://wiki.postgresql.org/wiki/Running_a_Commitfest) |
| Release Management Team (RMT) | A small group that tracks open items and makes the calls between feature freeze and release. | [Release Management Team](https://wiki.postgresql.org/wiki/Release_Management_Team) |
| Security team | Handles privately reported vulnerabilities and coordinates fixes and CVEs. | [Security](https://www.postgresql.org/support/security/) |
| Core team | A small steering group for release timing, policy and confidential matters. It does not decide individual patches. | [Core team](https://www.postgresql.org/developer/core/) |

Decisions are made by rough consensus on the lists. Technical objections have to be answered with arguments or data, not votes. The tone is direct; the [Mailing Lists](https://wiki.postgresql.org/wiki/Mailing_Lists) page asks newcomers to expect blunt technical criticism, ask for clarification, and assume good intent. Personal attacks are not tolerated, and a [Code of Conduct](https://www.postgresql.org/about/policies/coc/) applies to all project spaces.

### The annual cycle

One major version ships each year, and development of the next one runs on the `master` branch. As of December 2026, PostgreSQL 19 is the current release (19 November 2026) and `master` is PostgreSQL 20 development, planned for September 2027 per the [roadmap](https://www.postgresql.org/developer/roadmap/).

Review work is concentrated in five month-long commitfests: July, September, November, January and March. The March commitfest ends at feature freeze, usually in early April. After that only fixes, tests and documentation go into the release branch while betas are tested. The [commitfest help page](https://commitfest.postgresql.org/help/) describes the schedule.

<svg viewBox="0 0 760 292" role="img" aria-label="PostgreSQL 20 development cycle: five commitfests, then feature freeze and stabilization" style="width:100%;min-width:38rem;height:auto;display:block"><text x="24" y="28" font-size="15" font-weight="600" style="fill:currentColor">PostgreSQL 20: five commitfests, then freeze and stabilization</text> <text x="24" y="48" font-size="11.5" style="fill:#888">Months from July 2026 to September 2027. Freeze and release timing follow the usual pattern.</text><line x1="150" x2="150" y1="100" y2="268" style="stroke:currentColor"></line> <line x1="189" x2="189" y1="100" y2="268" style="stroke:currentColor"></line><line x1="228" x2="228" y1="100" y2="268" style="stroke:currentColor"></line><line x1="267" x2="267" y1="100" y2="268" style="stroke:currentColor"></line><line x1="306" x2="306" y1="100" y2="268" style="stroke:currentColor"></line><line x1="345" x2="345" y1="100" y2="268" style="stroke:currentColor"></line><line x1="384" x2="384" y1="100" y2="268" style="stroke:currentColor"></line><line x1="423" x2="423" y1="100" y2="268" style="stroke:currentColor"></line><line x1="462" x2="462" y1="100" y2="268" style="stroke:currentColor"></line><line x1="501" x2="501" y1="100" y2="268" style="stroke:currentColor"></line><line x1="540" x2="540" y1="100" y2="268" style="stroke:currentColor"></line><line x1="579" x2="579" y1="100" y2="268" style="stroke:currentColor"></line><line x1="618" x2="618" y1="100" y2="268" style="stroke:currentColor"></line><line x1="657" x2="657" y1="100" y2="268" style="stroke:currentColor"></line><line x1="696" x2="696" y1="100" y2="268" style="stroke:currentColor"></line><line x1="735" x2="735" y1="100" y2="268" style="stroke:currentColor"></line><line x1="150" x2="735" y1="100" y2="100" stroke-width="1.25" style="stroke:currentColor"></line><line x1="384" x2="384" y1="64" y2="100" style="stroke:currentColor"></line><text x="154" y="76" font-size="11.5" font-weight="600" style="fill:#888">2026</text> <text x="388" y="76" font-size="11.5" font-weight="600" style="fill:#888">2027</text> <text x="169.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Jul</text> <text x="208.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Aug</text> <text x="247.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Sep</text> <text x="286.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Oct</text> <text x="325.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Nov</text> <text x="364.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Dec</text> <text x="403.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Jan</text> <text x="442.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Feb</text> <text x="481.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Mar</text> <text x="520.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Apr</text> <text x="559.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">May</text> <text x="598.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Jun</text> <text x="637.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Jul</text> <text x="676.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Aug</text> <text x="715.5" y="93" font-size="11.5" text-anchor="middle" style="fill:#888">Sep</text> <text x="24" y="132" font-size="13" style="fill:currentColor">Commitfests</text> <rect x="152" y="117" width="35" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="169.5" y="132" font-size="11.5" text-anchor="middle" style="fill:currentColor">1</text> <rect x="230" y="117" width="35" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="247.5" y="132" font-size="11.5" text-anchor="middle" style="fill:currentColor">2</text> <rect x="308" y="117" width="35" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="325.5" y="132" font-size="11.5" text-anchor="middle" style="fill:currentColor">3</text> <rect x="386" y="117" width="35" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="403.5" y="132" font-size="11.5" text-anchor="middle" style="fill:currentColor">4</text> <rect x="464" y="117" width="35" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="481.5" y="132" font-size="11.5" text-anchor="middle" style="fill:currentColor">final</text> <line x1="501" x2="501" y1="100" y2="268" stroke-width="1.25" stroke-dasharray="4 4" style="stroke:currentColor"></line><path d="M501 160l8 8-8 8-8-8z" style="fill:currentColor"></path><text x="24" y="172" font-size="13" font-weight="600" style="fill:currentColor">Feature freeze</text> <text x="515" y="172" font-size="11.5" style="fill:currentColor">usually early April</text> <text x="24" y="212" font-size="13" style="fill:currentColor">Betas and fixes</text> <rect x="503" y="197" width="191" height="22" rx="6" stroke-width="1.25" style="fill:Canvas;stroke:currentColor"></rect><text x="598.5" y="212" font-size="11.5" text-anchor="middle" style="fill:currentColor">fixes, tests and docs only</text> <text x="24" y="252" font-size="13" style="fill:currentColor">Release 20.0</text> <path d="M715.5 240l8 8-8 8-8-8z" style="fill:currentColor"></path><text x="701.5" y="252" font-size="11.5" text-anchor="end" style="fill:currentColor">planned for September 2027</text></svg>

Each numbered block is a month-long commitfest. The final one in March runs into feature freeze, after which the release takes only fixes, tests and documentation until it ships.

### Supported branches

Each major version is supported for five years and receives minor releases that contain only bug and security fixes. PostgreSQL 15 through 19 are supported today; 14 reached end of life on 12 November 2026. The full table is on the [versioning policy](https://www.postgresql.org/support/versioning/) page.

This split drives most process rules:

- **New features go to `master` only.** A feature posted in February will be reviewed for the next major version, not the one about to freeze.
- **Bug fixes are back-patched.** A committer applies the fix to every supported branch that has the bug, so a fix must be small, safe and must not change behavior or binary interfaces that extensions rely on.
- **Bug reports should name the exact minor version.** The first question on any report is whether the latest minor release still shows the problem.
- **Beta season needs testers.** Between the first beta and release, testing your own workload against the beta is a real contribution. See [beta information](https://www.postgresql.org/developer/beta/).

## Mailing lists and email etiquette

The mailing lists are the project’s record: a bug, review or decision that is not on a list does not exist for process purposes. Everything you send is public and archived permanently, so write as if a stranger will read it in five years.

### Which list to use

| List | Use it for |
| --- | --- |
| [pgsql-bugs](https://www.postgresql.org/list/pgsql-bugs/) | Bug reports against released versions and the follow-up discussion. The web bug form posts here. |
| [pgsql-hackers](https://www.postgresql.org/list/pgsql-hackers/) | Patches, design proposals, internals, and problems in unreleased code (`master` and betas). High volume. |
| [pgsql-general](https://www.postgresql.org/list/pgsql-general/) | Usage questions, and “is this a bug or am I doing it wrong?” when you are unsure. |
| [pgsql-docs](https://www.postgresql.org/list/pgsql-docs/) | Documentation errors and improvements. |
| [pgsql-performance](https://www.postgresql.org/list/pgsql-performance/) | Slow queries and tuning. Read [Slow Query Questions](https://wiki.postgresql.org/wiki/SlowQueryQuestions) first. |
| [pgsql-committers](https://www.postgresql.org/list/pgsql-committers/) | Automated, one email per commit. Reading it daily is the cheapest way to learn what finished work looks like. |
| [pgsql-announce](https://www.postgresql.org/list/pgsql-announce/) | Releases and security announcements. |

Security vulnerabilities never go to a public list; see the bug-reporting section. The [full list directory](https://www.postgresql.org/list/) has the rest.

### Getting set up

1. **Create a community account** at [postgresql.org/account](https://www.postgresql.org/account/). The same login works for list subscriptions, the bug form, the commitfest app and the wiki. Do it early: a new account goes through a cool-off period of about a week before the commitfest app accepts it. If that blocks you, ask on pgsql-www for it to be shortened.
2. **Subscribe** through [lists.postgresql.org](https://lists.postgresql.org/). You can post without subscribing, but non-subscriber posts are held for moderation and arrive late.
3. **Filter list mail into folders** using the `List-Id` header, and use a threaded view. pgsql-hackers is a firehose; nobody reads all of it. Skim subjects and follow the threads in your area.
4. **Set your client to plain text** and turn off any corporate confidentiality footer.

### Rules of the road

These come from the [Mailing Lists](https://wiki.postgresql.org/wiki/Mailing_Lists) wiki page and long-standing practice.

- **Reply inline, below the text you are answering.** Trim the quote to the relevant lines. Top-posting is the fastest way to mark yourself as new.
- **Reply-all.** Keep the list and everyone already on the thread in the recipients. Many developers filter on being addressed directly.
- **Keep the thread intact.** Reply to the actual message so the `In-Reply-To` header is set. Do not paste text into a fresh email; tools such as the commitfest app and cfbot follow threads by those headers.
- **Joining a thread you never received.** Open the message in the web archive, log in, and use “Resend email” or “Download mbox”, then reply-all from your mail client.
- **Attach patches as files.** Pasted diffs get their whitespace mangled. Use a `.patch` or `.diff` extension so mail clients and the archive display them as text.
- **One topic per thread, one list per topic.** Do not cross-post, and do not write to developers privately about something that belongs on a list.
- **Be patient, then nudge once.** People answer in spare time. After a week or so of silence a single polite follow-up on the same thread is fine.
- **Link to messages by Message-ID.** The short form `https://postgr.es/m/<message-id>` is what commit messages and reviews use.

### Reading the archives

Search the [archives](https://www.postgresql.org/list/) before you report or propose anything. Most ideas have been discussed before, and the earlier thread tells you which objections you will need to answer. The jargon is dense at first; the glossary at the end of this guide and Greg Sabino Mullane’s [list-language guide](https://www.crunchydata.com/blog/understanding-the-postgres-hackers-mailing-list) cover most of it.

## Setting up a build and test environment

You need a source build with assertions enabled before you can test a patch, reproduce a bug on `master`, or write code. Budget an hour the first time; after that a rebuild takes seconds to minutes.

### Platform and prerequisites

Linux, macOS and FreeBSD are the easiest hosts. On Windows, WSL2 is the gentlest start; native Windows builds work but add friction. The authoritative list of required software is in the [installation requirements](https://www.postgresql.org/docs/current/install-requirements.html).

On Debian or Ubuntu this is a reasonable starting set (package names differ on other distributions):

```
sudo apt-get install build-essential git meson ninja-build pkg-config \
  bison flex perl libreadline-dev zlib1g-dev libicu-dev \
  libipc-run-perl gdb ccache
```

### Get the source

```
git clone https://git.postgresql.org/git/postgresql.git
cd postgresql
```

The [GitHub mirror](https://github.com/postgres/postgres) has the same history. Fork it if you want CI on your own branches (below).

### Build

PostgreSQL has two build systems in the tree, Meson and the older Autoconf/Make. Both are documented for PostgreSQL 19, and both must keep working, so a patch that adds a source file has to update a `meson.build` and a `Makefile`. Pick one for daily use.

Meson ([docs](https://www.postgresql.org/docs/current/install-meson.html)):

```
meson setup build --prefix=$HOME/pg/master \
  --buildtype=debug -Dcassert=true -Dtap_tests=enabled -Dinjection_points=true
ninja -C build
ninja -C build install
```

Autoconf and Make ([docs](https://www.postgresql.org/docs/current/install-make.html)):

```
./configure --prefix=$HOME/pg/master --enable-cassert --enable-debug \
  --enable-tap-tests --enable-injection-points --enable-depend \
  CFLAGS="-Og -ggdb -fno-omit-frame-pointer"
make -s -j8
make install
```

| Option | Why you want it |
| --- | --- |
| `cassert` | Turns on `Assert()` checks throughout the server. Many bugs show up as assertion failures long before they corrupt anything. |
| debug build | Keeps symbols and reduces optimization so gdb can show variables and line numbers. |
| TAP tests | Enables the Perl-driven test suites for replication, recovery, client tools and more. Needs the `IPC::Run` Perl module. |
| injection points | Lets certain tests pause the server at exact code locations. Tests that need them are skipped otherwise. |

Assertion and debug builds are slow. For any performance measurement, make a second build directory with assertions off and optimization on (`--buildtype=release -Dcassert=false`), and say in your email which build produced the numbers.

### Run the tests

| What | Meson | Make |
| --- | --- | --- |
| Core SQL regression tests (a minute or two) | `meson test -C build --suite setup --suite regress` | `make check` |
| Everything: regression, isolation, TAP, contrib | `meson test -C build` | `make check-world -j8` |
| One suite | `meson test -C build --suite setup --suite recovery` | `make -C src/test/recovery check` |
| One TAP script | `meson test -C build --suite setup`, then `meson test -C build recovery/001_stream_rep` | `make -C src/test/recovery check PROVE_TESTS='t/001_stream_rep.pl'` |
| Against a server you already started | `meson test -C build --setup running` | `make installcheck` |

Run the full suite on unmodified `master` first, so you know your environment is clean before a patch is involved. Do not run tests as root; the temporary server refuses to start.

When a regression test fails, the difference between expected and actual output is written to `regression.diffs` (under `build/testrun/` with Meson, under the test directory with Make). TAP test logs land in a `log` directory beside it. Reading those two is most of test debugging. The [regression test chapter](https://www.postgresql.org/docs/current/regress.html) covers options such as `PG_TEST_EXTRA` for the suites that are off by default.

### Run a scratch server

```
export PATH=$HOME/pg/master/bin:$PATH
initdb -D $HOME/pg/data-master
pg_ctl -D $HOME/pg/data-master -l $HOME/pg/master.log start
createdb test
psql test
pg_ctl -D $HOME/pg/data-master stop
```
- Keep one install prefix and one data directory per branch. `git worktree` is convenient for holding `master` and a back branch side by side.
- If a packaged PostgreSQL already uses port 5432, set `PGPORT` to something else before `initdb` and `pg_ctl`.
- After pulling new commits the server may refuse to start on an old data directory because the catalog version changed. On `master` that is normal: remove the scratch data directory and run `initdb` again.

### CI on your own fork

The project’s CI definition lives in the tree and runs on GitHub Actions. It builds and tests on Linux, macOS and Windows, including compiler-warning and sanity-check jobs, which is more coverage than one laptop gives you. To switch it on for a fork, enable the `pg-ci.yml` workflow on the fork’s Actions page and create a repository variable `PG_CI_ENABLED` with value `1`. The steps are in [`src/tools/ci/README`](https://github.com/postgres/postgres/blob/master/src/tools/ci/README).

Guides written before June 2026 describe Cirrus CI and a `.cirrus.yml` file. Cirrus CI shut down on 1 June 2026 and the project moved to GitHub Actions, so ignore those instructions.

### Editor and navigation

- Sample editor settings for the project’s tab and brace style are in `src/tools/editors`.
- Meson writes `build/compile_commands.json`, which `clangd` and most IDEs use for jump-to-definition.
- `git config blame.ignoreRevsFile .git-blame-ignore-revs` hides the bulk reformatting commits from `git blame`.
- Ready-made setups exist: a [dev container](https://github.com/pghacking/.devcontainer) and the [PostgreSQL Hacker Helper](https://github.com/ashenBlade/postgres-dev-helper) extension for VS Code.

## Reporting bugs well

A bug report gets fixed when a developer can reproduce the problem in a few minutes from the email alone. Every piece of advice below serves that one goal. The two primary sources are the documentation chapter [Bug Reporting Guidelines](https://www.postgresql.org/docs/current/bug-reporting.html) and the wiki’s [Guide to reporting problems](https://wiki.postgresql.org/wiki/Guide_to_reporting_problems).

### Decide whether it is a bug

The documentation counts these as bugs: a program crashes or dies on a fatal signal; it produces wrong output; it rejects input the documentation says is valid; it silently accepts invalid input; or PostgreSQL fails to build or install on a supported platform following the instructions. Slowness and departures from the SQL standard are not automatically bugs.

Before you write the report:

- **Upgrade to the latest minor release** of your major version and retest. Reports against old minor versions are usually answered with “please upgrade”.
- **Check that your major version is still supported.** If it is not, reproduce on one that is.
- **Search the pgsql-bugs archive and the release notes** for the error text. The bug may already be fixed or known.
- **Reproduce on community PostgreSQL.** If you run a fork, a managed service, or a vendor build, and cannot reproduce on the community release, the report belongs with that vendor. The same goes for extensions and drivers, which have their own trackers.
- **If you are unsure**, ask on pgsql-general first. That is what the Mailing Lists page recommends.

### Where to send it

| Kind of problem | Where it goes |
| --- | --- |
| Bug in a released version | The [bug report form](https://www.postgresql.org/account/submitbug/), which assigns a bug number and posts to pgsql-bugs, or email `pgsql-bugs@lists.postgresql.org` directly. |
| Security vulnerability | `security@postgresql.org` only. Never a public list. |
| Documentation error | `pgsql-docs@lists.postgresql.org`, naming the page and section. |
| Problem in unreleased code (`master` or a beta) | pgsql-hackers, ideally as a reply on the thread of the commit that caused it. |

The [security page](https://www.postgresql.org/support/security/) defines a vulnerability as something that lets a user reach privileges or data they are not permitted, or run arbitrary code through a PostgreSQL process. Things a superuser can do are not vulnerabilities, and a crash that an authenticated user triggers with valid SQL is normally an ordinary bug. When in doubt, use the security address and let the team decide.

### What to include

1. **Exact version.** The full output of `SELECT version();`.
2. **How it was installed.** Which package repository, or the configure or meson options if built from source.
3. **Platform.** Operating system, version, and CPU architecture.
4. **A self-contained reproduction.** A script that starts from an empty database: `CREATE TABLE`, the data, then the failing statement. It should run with `psql -X -f repro.sql`.
5. **Actual output, copied as text.** Never a screenshot, never “it didn’t work”. In psql run `\set VERBOSITY verbose` first so the error includes its SQLSTATE and source location.
6. **Expected output**, and why you expect it.
7. **Non-default settings.** `SELECT name, current_setting(name), source FROM pg_settings WHERE source NOT IN ('default', 'override');`
8. **Extensions and preloaded libraries.** `\dx` and the value of `shared_preload_libraries`.
9. **Relevant server log lines** around the failure.
10. **For a crash or hang, a stack trace.** The next section shows how.

State facts. The documentation is blunt that guesses about the cause or the faulty code are less useful than exact steps and output. If you do have an analysis, put it after the facts and label it as analysis.

A report shaped like this is easy to act on:

```
Subject: Wrong result from <feature> with <condition> on 19.0

Version:  PostgreSQL 19.0 on x86_64-pc-linux-gnu, compiled by gcc ...
Install:  apt.postgresql.org packages, Debian 13
Settings: all default except work_mem = 64MB

Steps (empty database):
    CREATE TABLE t (...);
    INSERT INTO t SELECT ... FROM generate_series(1, 1000);
    SELECT ...;

Actual:   <pasted output>
Expected: <what you expected, and why>

Notes:    Reproduces on 18.7 as well. Does not reproduce on 17.12.
```

### Shrink the reproduction

A small test case is the most valuable thing you can add. Remove tables, columns, rows, indexes and settings one at a time while the failure still happens. Replace real data with `generate_series`. For problems that need two sessions, write numbered steps per session. Never post private data. If you cannot shrink it, report anyway; the documentation says minimizing is encouraged, not required.

### Bisect regressions

If something worked in one version and fails in a later one, `git bisect` can name the exact commit that changed the behavior. That usually gets a fast response, because the commit’s author and committer are known.

```
git bisect start
git bisect bad  REL_19_0
git bisect good REL_18_0
git bisect run ./check.sh
```

`check.sh` builds the tree, runs `initdb` on a fresh directory, runs your reproduction, and exits 0 for good, 1 for bad, or 125 when that revision cannot be built. Report the commit hash and subject line, and add the people named in that commit to the recipients.

### After you send it

- **Answer every question you are asked.** Ignoring some of them discourages the people helping.
- **Test proposed fixes and say so on the thread.** A confirmation that a patch fixes your case is what a committer needs to proceed, and it earns a credit in the commit message.
- **Expect the fix in the next minor release.** Those are scheduled about every two months; the dates are on the [roadmap](https://www.postgresql.org/developer/roadmap/).
- **Avoid the classic mistakes:** claiming an emergency, cross-posting, reposting, mailing a developer privately, or insisting a helper is wrong without testing their suggestion.

### Triage other people’s reports

You do not need a bug of your own to contribute here. Read pgsql-bugs, pick an unanswered report, and try to reproduce it on the latest minor release and on `master`. Then reply with what you found: whether it reproduces, on which branches, a smaller test case, or a bisect result. The wiki’s [So, you want to be a developer?](https://wiki.postgresql.org/wiki/So,_you_want_to_be_a_developer%3F) page recommends exactly this as a first activity.

## Gathering diagnostics

The right evidence depends on the symptom, and collecting it before you are asked saves a round trip on the list. The wiki page [Getting a stack trace of a running PostgreSQL backend on Linux/BSD](https://wiki.postgresql.org/wiki/Getting_a_stack_trace_of_a_running_PostgreSQL_backend_on_Linux/BSD) is the reference for most of this section.

| Symptom | Collect |
| --- | --- |
| An error you can reproduce | The verbose error text, and a backtrace from the point where the error is raised. |
| A backend crash (the log says a server process was terminated by a signal) | A core dump and `bt full` from it, plus the surrounding log lines. |
| A hang or a backend spinning on CPU | Several stack traces taken a few seconds apart, and the session’s row in `pg_stat_activity`. |
| Wrong query results | The reproduction script, and `EXPLAIN (ANALYZE, BUFFERS)` output as text. |
| A slow query | What [Slow Query Questions](https://wiki.postgresql.org/wiki/SlowQueryQuestions) asks for. |
| Suspected data corruption | Stop, copy the data directory before trying anything, then read [Corruption](https://wiki.postgresql.org/wiki/Corruption). |

### Error details without a debugger

In psql, `\set VERBOSITY verbose` makes every error print its SQLSTATE and the C function and source line that raised it. `\errverbose` re-prints the most recent error that way if you forgot. On the server side, `log_error_verbosity = verbose` puts the same detail in the log.

The setting `backtrace_functions` goes one step further. Give it the function name from the error’s `LOCATION` line, and the server writes a stack backtrace to its log whenever an error is raised in that function. It needs superuser, and symbols must be available.

```
\set VERBOSITY verbose
SELECT 1/0;
-- ERROR:  22012: division by zero
-- LOCATION:  int4div, int.c:<line>
SET backtrace_functions = 'int4div';
SELECT 1/0;      -- the backtrace is now in the server log
```

### Debug symbols first

A trace full of `?? ()` entries is useless, and the wiki asks you not to send one. Packaged builds ship symbols separately, as `-dbgsym` packages on Debian and Ubuntu and `debuginfo` packages on Fedora and RHEL. The wiki links the per-distribution instructions. A source build with debugging enabled already has them.

### Stack trace from a running backend

Find the process ID of the session: run `SELECT pg_backend_pid();` in it before the problem statement, or look it up in `pg_stat_activity`. Then attach:

```
sudo gdb -p <pid>
(gdb) set pagination off
(gdb) set logging file debuglog.txt
(gdb) set logging on
(gdb) bt
(gdb) cont
```
- **For a hang or busy loop**, press Ctrl-C, run `bt`, then `cont`, and repeat a few times. Several traces show whether the backend is stuck in one place or moving.
- **Leave cleanly** with `detach` and then `quit`.
- **An attached backend is paused.** It may be holding locks that block other sessions, so be quick on any system other people use.
- **For a one-shot trace**, `sudo gdb -p <pid> -batch -ex bt` prints the stack and detaches.

### Trace at the moment an error is raised

```
(gdb) handle SIGUSR1 noprint pass
(gdb) b errfinish
(gdb) cont
```

Run the failing statement in that session, and when gdb stops, run `bt`. The breakpoint also fires for notices and log messages, so you may need to `cont` past a few. The [Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ#What_debugging_features_are_available.3F) shows a conditional breakpoint that stops only on real errors.

### Core dumps for crashes

When you cannot predict which backend will crash, let the operating system save a core file.

1. Allow core files where the server starts: `ulimit -c unlimited` in the start script, or start with `pg_ctl -c`. On systemd-based distributions, `coredumpctl` usually captures them for you.
2. Confirm with a deliberate test on a scratch server: `kill -ABRT <backend pid>`.
3. Open the core with the exact binary that produced it: `gdb /path/to/postgres /path/to/core`.
4. Run `bt full`, which also prints local variables.

A core file includes shared memory, so with a large `shared_buffers` it can be many gigabytes and take minutes to write. The wiki suggests lowering `shared_buffers` temporarily while hunting a crash.

### The state of a live system

For hangs and lock problems, the catalog views often answer the question without a debugger:

```
SELECT pid, state, wait_event_type, wait_event, xact_start, query
FROM pg_stat_activity WHERE state <> 'idle';

SELECT pid, pg_blocking_pids(pid) FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

For memory growth in one backend, `SELECT pg_log_backend_memory_contexts(<pid>);` writes its memory usage to the server log.

### Other platforms and deeper tools

- **macOS:** `lldb -p <pid>` and then `bt` does the same job as gdb.
- **Windows:** the wiki has a separate page, linked from [Generating a stack trace of a PostgreSQL backend](https://wiki.postgresql.org/wiki/Generating_a_stack_trace_of_a_PostgreSQL_backend).
- **Record and replay:** the same wiki page documents `rr`, which records a failing run so you can step backwards from the crash. It is the strongest tool for bugs that are hard to reproduce.
- **Memory errors:** see [Valgrind](https://wiki.postgresql.org/wiki/Valgrind).
- **On-disk pages:** the [`pageinspect`](https://www.postgresql.org/docs/current/pageinspect.html) extension and [pg\_hexedit](https://github.com/petergeoghegan/pg_hexedit).

When you post a trace, attach it as a text file and say what kind of build produced it: packages or source, and whether assertions were enabled.

## Reviewing and testing patches

Anyone may review any patch; there is no assignment and no permission to ask for. The wiki’s [Reviewing a Patch](https://wiki.postgresql.org/wiki/Reviewing_a_Patch) page puts the bar at being able to apply a patch and use the feature. A reviewer’s job is to catch problems early and reduce the committer’s load, not to certify correctness.

### Where patches are

- **The commitfest app**, [commitfest.postgresql.org](https://commitfest.postgresql.org/). Each entry links to its mailing-list thread and shows authors, reviewers, status and CI results. The [help page](https://commitfest.postgresql.org/help/) explains it. The app is an index; the thread is the truth.
- **Threads on pgsql-bugs.** Fixes are often posted as replies to the bug report and never registered anywhere. Testing those and replying is review too.
- **cfbot**, [cfbot.cputube.org](https://cfbot.cputube.org/). It applies every registered patch to current `master`, runs CI on it, and shows which ones no longer apply. See the [Cfbot](https://wiki.postgresql.org/wiki/Cfbot) wiki page.

### How a patch moves

<svg viewBox="0 0 760 392" role="img" aria-label="Patch lifecycle: a patch loops between review and revision until a committer pushes it" style="width:100%;min-width:38rem;height:auto;display:block"><defs><marker id="pg-life-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0 10 5 0 10z" style="fill:currentColor"></path></marker></defs><text x="24" y="28" font-size="15" font-weight="600" style="fill:currentColor">A patch loops between review and revision until a committer pushes it</text> <text x="24" y="48" font-size="11.5" style="fill:#888">Box names in the lower rows are the status values shown in the commitfest app.</text><path d="M224 1e2h44" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path> <path d="M468 1e2h44" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M612 128v29H124v29" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M224 214h44" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M468 214h44" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M96 242v60" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M152 302V242" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M368 242v76H224" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><path d="M224 342H512" stroke-width="1.25" marker-end="url(#pg-life-arrow)" style="fill:none;stroke:currentColor"></path><rect x="24" y="72" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="124" y="96" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Patch posted</text> <text x="124" y="112" font-size="11.5" text-anchor="middle" style="fill:#888">emailed to pgsql-hackers</text> <rect x="268" y="72" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="368" y="96" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Registered</text> <text x="368" y="112" font-size="11.5" text-anchor="middle" style="fill:#888">added to the commitfest app</text> <rect x="512" y="72" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="612" y="96" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">cfbot runs CI</text> <text x="612" y="112" font-size="11.5" text-anchor="middle" style="fill:#888">again on every new version</text> <rect x="24" y="186" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="124" y="210" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Needs review</text> <text x="124" y="226" font-size="11.5" text-anchor="middle" style="fill:#888">anyone may review and test</text> <rect x="268" y="186" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="368" y="210" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Ready for Committer</text> <text x="368" y="226" font-size="11.5" text-anchor="middle" style="fill:#888">reviewers are satisfied</text> <rect x="512" y="186" width="200" height="56" rx="8" stroke-width="2" style="fill:currentColor;fill-opacity:.12;stroke:currentColor"></rect><text x="612" y="210" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Committed</text> <text x="612" y="226" font-size="11.5" text-anchor="middle" style="fill:#888">pushed by a committer</text> <rect x="24" y="302" width="200" height="56" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="124" y="326" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Waiting on Author</text> <text x="124" y="342" font-size="11.5" text-anchor="middle" style="fill:#888">reply or new version owed</text> <rect x="512" y="294" width="200" height="72" rx="8" stroke-width="1.25" style="fill:none;stroke:currentColor"></rect><text x="612" y="318" font-size="13" text-anchor="middle" font-weight="600" style="fill:currentColor">Closed without commit</text> <text x="612" y="334" font-size="11.5" text-anchor="middle" style="fill:#888">Returned with Feedback,</text><text x="612" y="350" font-size="11.5" text-anchor="middle" style="fill:#888">Rejected or Withdrawn</text> <text x="88" y="276" font-size="11.5" text-anchor="end" style="fill:#888">comments</text> <text x="160" y="276" font-size="11.5" style="fill:#888">new version</text> <text x="378" y="276" font-size="11.5" style="fill:#888">committer asks for changes</text> <text x="368" y="358" font-size="11.5" text-anchor="middle" style="fill:#888">author goes quiet</text></svg>

Most patches go round the review loop several times before a committer picks them up. A committer can also reject a patch, and an author can withdraw one, at any point.

| Status | Meaning |
| --- | --- |
| Needs review | Waiting for someone to review or give direction. |
| Waiting on Author | Review comments are outstanding; the author owes a new version or an answer. |
| Ready for Committer | Non-committer reviewers think it is ready. A committer may still ask for changes. |
| Committed | A committer pushed it. |
| Returned with Feedback | Changes were requested and the author went quiet. It can be reopened later. |
| Rejected | The feature is not wanted or the design is seriously flawed; the thread says why. |
| Withdrawn | The author gave it up. |

When a commitfest closes, patches with recent email activity and working CI move to the next one automatically. Patches that have gone quiet or have failed CI for weeks are left behind, and the author is asked to move or close them.

### Pick a patch

- **Start small and close to what you know.** Documentation, psql, client tools, `contrib` modules and SQL-level features can be tested without reading much C.
- **Prefer patches with no reviewer listed**, or bug fixes.
- **Partial reviews count.** Testing behavior and reading the docs is useful even if you cannot judge the locking. Say which parts you covered.
- **Sign up in the app when you start**, not when you finish, so others can see it is taken. The wiki asks for a first response within about five days, even if it is only “I need more time”.

### Get the patch onto your tree

```
git checkout master && git pull
git checkout -b review-some-feature
# save the newest v<N>-*.patch attachments from the thread, then:
git am v7-*.patch
```
- `git am` applies patches made with `git format-patch`, keeping the author’s commit messages. For a plain diff, use `git apply file.diff` or `patch -p1 < file.diff`.
- If it does not apply, try `git am --3way`. If it still fails, the patch needs a rebase. Reporting that is a valid review result: say so on the thread and set the entry to Waiting on Author.
- cfbot also publishes each entry as a branch in [its GitHub repository](https://github.com/postgresql-cfbot/postgresql), which saves downloading attachments.
- Always take the whole numbered set from one email. A series such as `0001` to `0004` is meant to be applied in order.

Then build with assertions enabled and run the full test suite before you try anything by hand.

### What to check

The wiki splits a review into phases. Do the ones you can, in this order, and name them in your email.

| Phase | Questions to answer |
| --- | --- |
| Submission | Does it apply to current `master`? Does it build without warnings? Does it include tests and documentation? |
| Usability | Does it do what the email says? Is the behavior wanted? Does PostgreSQL already have it another way? Does it follow the SQL standard or agreed behavior? Does `pg_dump` handle it? |
| Feature test | Does it work as advertised? Which corner cases were missed? Can you trigger an assertion failure or a crash? |
| Performance | If it claims a speedup, can you measure it? Does it slow anything else down? Use a non-assert build. |
| Coding | Does it follow the coding conventions? Are comments accurate and sufficient? Is it portable? Does it do what it claims, correctly? |
| Architecture | Does it fit with the rest of the system, or does it create awkward dependencies? |

### Tests that need no C

These find real problems, and patch authors rarely try all of them.

- **Edge values:** NULLs, empty tables, empty strings, very large values, very long identifiers.
- **Object variety:** partitioned tables, inheritance, temporary and unlogged tables, foreign tables, views, each relevant data type.
- **Privileges:** run as a non-superuser; try with row-level security enabled.
- **Dump and upgrade:** `pg_dump` then restore, and `pg_upgrade` from the previous major version, if the patch adds or changes anything stored in the catalogs.
- **Concurrency and interruption:** two sessions at once; cancel with Ctrl-C partway; kill the server hard and check recovery.
- **Replication:** does a streaming standby replay it? Does logical replication cope?
- **Messages and docs:** are error messages clear? Build the documentation, read it as a user, and paste its examples into psql.
- **Do the new tests test the change?** Revert the source change but keep the patch’s tests. They should now fail. If they still pass, they are not testing the fix.

### Write the review

Reply on pgsql-hackers to the email that carries the version you reviewed, keeping the thread and recipients intact.

```
I reviewed v7 (all four patches) on top of commit 1a2b3c4d5, on
Debian 13 / x86_64, meson debug build with cassert.

Applies cleanly; builds without warnings; all tests pass.

What I tested: <what you did, with SQL someone can rerun>

Problems:
1. <most serious first, with a reproducer>
2. ...

Minor:
- <typos, comment wording, style>

Not reviewed: the WAL-logging changes in 0003.

I've set the entry to Waiting on Author.
```
- **Lead with what you did and on what.** Version, base commit, platform, build type.
- **Make every finding reproducible.** Include the SQL or the steps.
- **Separate blocking problems from nits.** Quote the relevant hunk inline and comment under it.
- **Say what you did not review.** A committer needs to know where coverage ends.
- **Criticize the code, not the author.** Ask why when something looks odd; there may be a reason.
- **Update the status** in the app afterwards, and come back when a new version is posted. Following one patch through several rounds teaches more than skimming ten.

Reviewers and testers are credited by name in the commit message, with `Reviewed-by` and `Tested-by` lines.

### Learn with others

- **Patch Review Workshop.** Paul Jungwirth runs one alongside commitfests: small teams each review a patch, then present to a group that includes experienced contributors. It is announced on the lists ([example](https://www.postgresql.org/message-id/CA%2BrenyUBg6Sjfe0Au3og4QAO%2BoAL8Wk2bHPAFpfvkdmxybjoow%40mail.gmail.com)) and coordinated on the PostgreSQL Hacking Discord.
- **Read strong reviews.** The wiki links an [example of a thorough review](http://archives.postgresql.org/pgsql-hackers/2009-07/msg01103.php); better still, follow threads in the area you care about and note how experienced reviewers phrase things.
- **Watch** David Steele’s [Reviewing PostgreSQL Patches for Fun and Profit](https://www.youtube.com/watch?v=FzNXFJ2-r0s).

## Reading the source when C is not your first language

You can review a great deal, and fix small things, by reading C you could not yet have written. PostgreSQL’s code is unusually regular: it has its own conventions for memory, errors, lists and data values, and it applies them everywhere. Learn about a dozen idioms and most functions become readable.

### Map of the tree

| Path | What lives there |
| --- | --- |
| `src/backend/parser` | The SQL grammar (`gram.y`) and parse analysis. |
| `src/backend/optimizer` | The planner. |
| `src/backend/executor` | Execution of plan nodes. |
| `src/backend/commands` | DDL and utility commands: `CREATE TABLE`, `VACUUM`, `COPY`, `EXPLAIN`. |
| `src/backend/catalog`, `src/include/catalog` | System catalogs. The `.dat` files hold their initial contents, including every built-in function. |
| `src/backend/access` | Table and index access methods (`heap`, `nbtree`, `gin`, `gist`) and `transam`, which is transactions and WAL. |
| `src/backend/storage` | Buffer manager, locks, file access, shared memory. |
| `src/backend/utils` | `adt` holds the built-in data types and SQL functions; also caches, error reporting, memory management, configuration. |
| `src/backend/replication` | Streaming and logical replication. |
| `src/backend/tcop` | The “traffic cop”: the main loop of a backend, in `postgres.c`. |
| `src/bin` | Client and server programs: `psql`, `pg_dump`, `pg_upgrade`, `initdb`. |
| `src/interfaces/libpq` | The C client library. |
| `src/test` | Regression, isolation, recovery and other test suites. |
| `contrib` | Extensions shipped with the core distribution. |
| `doc/src/sgml` | Documentation source. |

Many directories contain a `README` that explains the design in plain English, for example `src/backend/access/nbtree/README`, `src/backend/optimizer/README`, `src/backend/storage/lmgr/README` and `src/backend/utils/mmgr/README`. Read the README before the code.

### The path of a query

A simple query enters at `exec_simple_query()` in `tcop/postgres.c`. It passes through the raw parser, parse analysis, the rewriter, the planner and then the executor. Utility commands such as DDL branch off to `ProcessUtility()` and from there into `src/backend/commands`. The [backend flowchart](https://www.postgresql.org/developer/backend/) and the documentation’s [Overview of PostgreSQL Internals](https://www.postgresql.org/docs/current/overview.html) walk through each stage.

### Idioms you will see everywhere

| In the code | What it means |
| --- | --- |
| `palloc()`, `pfree()`, `MemoryContextSwitchTo()` | Memory is allocated in the current *memory context* and freed all at once when that context is reset, typically at the end of a query or transaction. That is why code rarely frees things one by one. |
| `ereport(ERROR, errcode(...), errmsg(...))` | Raises an error. It does **not return**: control jumps out, the transaction aborts, and cleanup is automatic. Functions therefore do not return error codes. |
| `elog(ERROR, "...")` | The same, for internal “cannot happen” conditions that users should never see. |
| `Assert(condition)` | An invariant, checked only in assert-enabled builds. Reading the asserts tells you what the author believed must be true. |
| `Datum`, `PG_FUNCTION_ARGS`, `PG_GETARG_INT32(0)`, `PG_RETURN_TEXT_P(x)` | `Datum` is a generic container for any SQL value. The macros are the calling convention for C functions callable from SQL. |
| `Node *`, `IsA(n, SeqScan)`, `castNode(Type, n)`, `makeNode(Type)` | Tagged structs that form parse trees and plan trees. Every node starts with a type tag, which works like a class hierarchy. |
| `List *`, `foreach(lc, list)`, `lfirst(lc)`, `lappend()` | The standard list type and its loop. |
| `StringInfo`, `appendStringInfo()` | A growable string buffer. |
| `text *`, `VARDATA_ANY()`, `text_to_cstring()` | SQL text values are length-prefixed, not NUL-terminated C strings. These convert between the two. |
| `Relation`, `table_open(oid, lockmode)`, `table_close()` | An open table or index. Opening always names a lock level, and the lock level is often what a review should question. |
| `SearchSysCache1()`, `GETSTRUCT()`, `ReleaseSysCache()` | Looking up a catalog row through the cache and reading its fields. Every lookup must be released. |
| `LWLockAcquire()`, `LockBuffer()`, `START_CRIT_SECTION()` | Low-level locking. Inside a critical section any error becomes a server-wide panic, so very little is allowed there. |
| `CHECK_FOR_INTERRUPTS()` | The point where a query cancel is noticed. A long loop without one cannot be cancelled. |
| `XLogInsert()` | Writes a WAL record. Any change made this way needs a matching replay routine for crash recovery and standbys. |

### A little C goes a long way

- **Headers and sources.** `.h` files declare; `.c` files define. `static` on a function means private to that file.
- **Pointers and structs.** `a->b` reads field `b` of the struct that `a` points to. Most of the code is passing struct pointers around.
- **Macros.** Names in capitals are usually macros, expanded as text before compilation. Jump to the definition when one confuses you.
- **No exceptions, destructors or generics.** PostgreSQL builds its own equivalents, which are the idioms in the table above.
- **A restricted dialect.** The project compiles as C11 but forbids `//` comments, variable-length arrays and declarations mixed in among statements. See [Miscellaneous Coding Conventions](https://www.postgresql.org/docs/current/source-conventions.html) and the wiki’s [PostgreSQL C Dialect](https://wiki.postgresql.org/wiki/The_PostgreSQL_C_Dialect).

### Finding your way around

- **Start from the error message.** `git grep -n "text of the message"` takes you to where it is raised. For a bug, that is the fastest way in.
- **From a SQL function to its C code.** Look the function up in `src/include/catalog/pg_proc.dat`; the `prosrc` field is the C function name.
- **From a SQL command to its code.** Find the grammar rule in `gram.y`, note the node type it builds (for example `CreateStmt`), then `git grep` for that type.
- **Ask the history why.** `git blame` and `git log -S'symbol'` lead to the commit that added a line. Its message ends with a `Discussion:` link to the mailing-list thread where the design was argued out.
- **Browse cross-referenced source** at [doxygen.postgresql.org](https://doxygen.postgresql.org/).
- **Watch it run.** In gdb, set a breakpoint on a function, then use `bt`, `next`, `step`, `finish` and `p *variable`. `call pprint(node)` prints any node tree to the server log.
- **Printf debugging is respectable.** A temporary `elog(LOG, "value is %d", x)` is often quicker than a debugger. Remove it before you post.
- **Use the tests as examples.** Find a regression test that exercises the code you are reading. The [coverage report](https://coverage.postgresql.org/) shows which lines the tests reach.

### Study material

- [The Internals of PostgreSQL](https://www.interdb.jp/pg/index.html) by Hironobu Suzuki, and [PostgreSQL 14 Internals](https://edu.postgrespro.com/postgresql_internals-14_en.pdf) by Egor Rogov. Both are free and explain storage, MVCC, WAL and the planner at the level you need.
- [A Tour of PostgreSQL Internals](https://www.postgresql.org/files/developer/tour.pdf) by Tom Lane: old, short, and still the best first overview of the query path.
- Bruce Momjian’s [internals presentations](https://momjian.us/main/presentations/internals.html).
- The [PostgreSQL Hacking Workshop](https://github.com/pghacking/workshop): a monthly recorded talk plus group discussion, aimed at people learning the internals.
- The curated [awesome list](https://github.com/pghacking/awesome) of hacking resources, grouped by subsystem.
- For the language itself, any short C text such as Kernighan and Ritchie is enough to start.

## Writing your first patch

A first patch should be small, clearly useful and uncontroversial, because its real purpose is to take you through the whole process once. The wiki’s [Submitting a Patch](https://wiki.postgresql.org/wiki/Submitting_a_Patch) is the governing page; Peter Eisentraut’s [How to submit a patch by email](https://peter.eisentraut.org/blog/2023/05/09/how-to-submit-a-patch-by-email-2023-edition) and Robert Haas’s [Posting Your Patch On pgsql-hackers](https://rhaas.blogspot.com/2024/08/posting-your-patch-on-pgsql-hackers.html) fill in the mechanics and the writing.

### Choose something small

Good first patches:

- **Documentation fixes.** A wrong example, an unclear paragraph, a missing cross-reference. The source is in `doc/src/sgml`.
- **Typos and inaccurate comments** in the code. Trivial fixes like these can be committed straight from the list.
- **Error message improvements.** A message that is unclear, lacks a useful detail, or breaks the style guide.
- **psql tab completion** for syntax that has none yet.
- **A missing test.** Find untested lines in the [coverage report](https://coverage.postgresql.org/) and add a regression test that reaches them.
- **A local bug fix.** A bug from pgsql-bugs that you have reproduced, where the fix is confined to one function.

Poor first patches:

- **Items from the [Todo list](https://wiki.postgresql.org/wiki/Todo).** The page itself warns that many are hard, some may be impossible, and some may not be wanted. Treat it as a reading list for past discussion.
- **Cleanups.** Reformatting, renaming variables, or reorganizing code to taste. These are rejected because they cost reviewers time and break other people’s patches.
- **Anything in the planner, executor, storage or WAL** that changes behavior. Review a few such patches first.

For anything beyond a trivial fix, ask before you build. Post a short message to pgsql-hackers stating the problem, the current behavior and the behavior you propose. For a bug, say on the bug’s thread that you are working on a fix. A few lines of design agreement up front can save weeks.

### Make the change

```
git checkout master && git pull
git checkout -b fix-foo-error-message
# edit, build, run tests
git commit -a
```
1. **Match the surrounding code.** Tabs displayed four columns wide, braces on their own lines, block comments in the project’s style. The rule in [Formatting](https://www.postgresql.org/docs/current/source-format.html) is to make new code look like the code around it. Comments should say why, not repeat what the code does.
2. **Write error messages by the book.** The [Error Message Style Guide](https://www.postgresql.org/docs/current/error-style-guide.html) covers wording, capitalization and when to add detail or hint lines.
3. **Add or update tests.** For SQL-visible behavior, edit a file under `src/test/regress/sql`, run the tests, check that the diff is exactly what you intended, then update the matching file under `expected`. A new test file must be added to `parallel_schedule`. Client tools, replication and recovery use Perl TAP tests under each component’s `t/` directory; a new TAP file must be listed in that directory’s `meson.build`.
4. **Update the documentation in the same patch.** Build it with `ninja -C build html` or `make -C doc/src/sgml html` and look at the result. See the [documentation guide](https://www.postgresql.org/docs/current/docguide.html).
5. **Run pgindent on the files you touched.** It lives in `src/tools/pgindent`, with a README. New typedef names must be added to `typedefs.list` or the indentation comes out wrong.
6. **Read your own diff.** `git diff master` and `git diff --check`. Remove unrelated hunks, stray whitespace and leftover debugging. The wiki’s [Creating Clean Patches](https://wiki.postgresql.org/wiki/Creating_Clean_Patches) is about exactly this step.
7. **Run everything.** The full test suite locally, then push the branch to your fork and let CI try the platforms you do not have.

Two things to leave alone. Do not bump the catalog version number; it conflicts with every other catalog patch, so the committer does it at commit time. Just mention in your email that one is needed. And for new catalog objects, pick OIDs from the 8000 to 9999 range that `src/include/catalog/unused_oids` suggests; the committer assigns final values.

### Turn it into patch files

```
git format-patch -v1 master --base master
```

This writes `v1-0001-<subject>.patch`, one file per commit. Write a real commit message for each: a short subject line, then a paragraph on what changes and why. If the work has separable steps, such as a refactoring followed by the behavior change, make them separate commits so they become a numbered series that can be reviewed and committed piece by piece.

### Send it

- **Where.** A new feature or improvement starts a new thread on pgsql-hackers. A bug fix goes as a reply on the bug’s thread.
- **Attach the files.** Do not paste them inline.
- **Lead with the point.** What the patch does and why it matters, in the first paragraph. A reader should not need to open the attachment or another thread to understand the purpose.
- **Link earlier discussion and say why each link is relevant.**
- **Answer the obvious objection before it is asked.** For a bug fix, show that you understand the cause. For a performance claim, give numbers for the best and the worst case and the script that produced them.
- **State the facts a reviewer needs.** The branch it applies to, that it builds and passes tests, which platforms you tried, and anything you know is unfinished. Put “WIP” in the subject if it is not meant for commit yet.
- **Register it.** Add the thread to the open commitfest in the [commitfest app](https://commitfest.postgresql.org/). Work that is not ready for general review can go in the Drafts commitfest, which still gets CI.
- **Check cfbot** a few minutes later to confirm it picked up the patch and that CI passes.

Posting a patch to the lists grants the project the right to distribute it under the [PostgreSQL License](https://www.postgresql.org/about/licence/). There is no contributor agreement to sign.

### Iterate

The wiki says to expect at least three versions of any non-trivial patch. That is normal, not a sign of failure.

- **Answer every review comment**, inline. Either make the change or explain why not.
- **Send new versions on the same thread.** Rebase onto current `master` (`git fetch origin && git rebase origin/master`), regenerate with `-v2`, and list what changed since the previous version.
- **Keep it applying.** When cfbot says the patch needs a rebase, do it promptly. Patches that sit broken are dropped from the commitfest.
- **Set the status back to Needs review** when you post a new version.
- **Summarize long threads.** After many messages, restate the current design and open questions so newcomers to the thread can join.
- **Review someone else’s patch.** Every commitfest submitter is expected to review at least one patch of similar size. It is also the most reliable way to get attention for your own.
- **Mind the calendar.** A new feature posted during the final commitfest or the beta period will wait until the next cycle opens.
- **Take rejection as information.** It normally comes with reasons, and “returned with feedback” means come back with a better version.

### Bug fixes and back branches

For a bug fix, say which supported branches have the bug; test them if you can. The committer applies the fix to each one. Keep such fixes minimal. On stable branches a fix must not change the layout of structs or the signatures of functions that extensions may use, because extensions compiled against an earlier minor release have to keep working.

### A note on AI assistants

As of December 2026 neither the wiki nor the documentation states a policy on AI-assisted contributions, and the question is under active discussion on pgsql-hackers ([thread](https://www.postgresql.org/message-id/fdea7b99-03f9-4ca1-8008-3eea5f2ee0ce%40app.fastmail.com)). Experienced committers have objected on the list to patches and emails posted without the sender’s own review and analysis; some have also said that using a tool as an aid is fine with them. Until norms settle, these rules are safe:

- **You are the author.** Be able to explain every line and defend the design without the tool.
- **Verify before you post.** Run the tests, reproduce the bug, check each factual claim.
- **Write your own emails.** Reviewer attention is the scarcest resource the project has.
- **Say when a tool did substantial work.** People are asking for that disclosure.

## What committers check, and what happens after commit

The wiki’s [Committing checklist](https://wiki.postgresql.org/wiki/Committing_checklist) is written for committers, but it is also the most concrete description of “done” the project has. Run the items that apply before you post, and reviewers can spend their time on substance.

### Checks you can run yourself

| Check | What it means for your patch |
| --- | --- |
| No compiler warnings | Build once without assertions as well; some warnings only appear in optimized builds. |
| Full test suite passes | `make check-world` or `meson test`, not only the core regression tests. |
| Documentation still builds | Even a small doc edit can break it, for example by removing something another page links to. |
| Error messages follow the style guide | Including no trailing newline in message strings. |
| Spelling and line length | Spell-check comments and docs; wrap lines much beyond 78 columns. |
| `pgindent` and `pgperltidy` run | Only on files you changed, so the diff stays small. |
| Test files registered | A new regression test is in the schedule; alternative expected-output files such as `foo_1.out` are updated too. |
| New settings documented in the sample file | A new configuration parameter also goes into `postgresql.conf.sample`, in the right group. |
| Exported variables marked | A new backend global that extensions might use needs `PGDLLIMPORT`, or Windows extension builds break. |
| Tests clean up after themselves | Roles, tablespaces and subscriptions created by tests are named `regress_...` and are dropped at the end. |
| User-reachable errors have an error code | A plain `elog(ERROR)` reports an internal error. If ordinary SQL can reach it, it needs `ereport` with an `errcode`. |
| Stable test output | `EXPLAIN` in a regression test uses `COSTS OFF`, so results do not vary between machines. |
| Header hygiene | Every `.c` file includes `postgres.h` (or `postgres_fe.h`) first; headers compile on their own. |

For patches that touch deeper machinery, committers may also run heavier tests: Valgrind, cache-clobbering builds, WAL consistency checking on a standby, or a query fuzzer. If your patch changes WAL records or cache invalidation, expect to be asked about those.

### The commit message and credit

The committer writes the final commit message, often from yours. The draft [Commit Message Guidance](https://wiki.postgresql.org/wiki/Commit_Message_Guidance) describes the layout: a short subject, a narrative, then one tag per line.

```
Fix incorrect result from <feature> when <condition>

<What was wrong, why, and how this change fixes it.>

Reported-by: Pat Reporter <pat@example.org>
Author: Your Name <you@example.org>
Reviewed-by: Sam Reviewer <sam@example.org>
Tested-by: Lee Tester <lee@example.org>
Discussion: https://postgr.es/m/<message-id>
Backpatch-through: 15
```

Names are copied from the `From:` line of list emails, so post under the name you want credited. `Backpatch-through: 15` means the fix went into every branch from 15 up to `master`. These tags are how reporters, reviewers and testers get recognized, and how release notes are assembled.

### After the push

- **The buildfarm takes over.** Volunteer-run machines build and test every branch on many operating systems, compilers and CPU architectures; results are at [buildfarm.postgresql.org](https://buildfarm.postgresql.org/). If your change turns machines red, help diagnose it quickly. A committer will revert a change that cannot be fixed promptly.
- **Review continues after commit.** Other developers read pgsql-committers and may raise problems on the original thread. Follow-up fixes are routine.
- **During beta, problems become open items.** The Release Management Team tracks them until each is fixed or the feature is reverted.
- **Releases pause commits briefly.** Stable branches are frozen from the Saturday before a minor release until it is tagged, which explains occasional quiet spells.
- **Your fix ships.** A bug fix appears in the next minor release of each affected branch; a feature appears in the next major version.

Your responsibility does not end at commit. Answering bug reports about your own change, and fixing them, is how trust accumulates. Committers are not hired or elected; they are invited after years of sustained, careful work as authors and reviewers.

## A learning path for the first 90 days

A few hours a week is enough to go from first build to first patch in about three months. The order matters more than the dates; move on when the boxes in a stage are ticked.

### Weeks 1 to 2: set up and listen

- Create a community account and subscribe to pgsql-hackers, pgsql-bugs and pgsql-committers, each filtered to its own folder.
- Read [Mailing Lists](https://wiki.postgresql.org/wiki/Mailing_Lists), the [Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ) and [So, you want to be a developer?](https://wiki.postgresql.org/wiki/So,_you_want_to_be_a_developer%3F)
- Build `master` with assertions and get the full test suite to pass.
- Fork the GitHub mirror and enable CI on it.
- Read a week of pgsql-committers. For three commits, follow the `Discussion:` link and skim the thread from first proposal to commit.
- Join the PostgreSQL Hacking Discord and read the channels for a while.

### Weeks 3 to 4: bugs and diagnostics

- Read the [Bug Reporting Guidelines](https://www.postgresql.org/docs/current/bug-reporting.html) and the [Guide to reporting problems](https://wiki.postgresql.org/wiki/Guide_to_reporting_problems).
- On your scratch server, run `SELECT pg_sleep(600);` in one session, attach gdb to that backend from another terminal, and read the backtrace.
- Produce a core file with `kill -ABRT` on a scratch backend and open it with `bt full`.
- Pick two recent pgsql-bugs reports, try to reproduce each on the latest minor release and on `master`, and reply with what you found.
- Bisect one regression to its commit, even one that is already fixed, for the practice.

### Weeks 5 to 8: review

- Read [Reviewing a Patch](https://wiki.postgresql.org/wiki/Reviewing_a_Patch) and the commitfest [help page](https://commitfest.postgresql.org/help/).
- Choose a small patch, sign up as its reviewer, apply it, test it and send a review.
- Stay with that patch through the author’s next version.
- Review a second patch in a different area, and this time read the code as well as testing the behavior.
- Read the `README` for the subsystem each patch touches.
- Join a Patch Review Workshop round if one is running.

### Weeks 9 to 12: write

- Read [Submitting a Patch](https://wiki.postgresql.org/wiki/Submitting_a_Patch) and the [coding conventions](https://www.postgresql.org/docs/current/source.html) chapter.
- Pick a documentation gap, unclear error message or missing test that you noticed while reviewing, and fix it.
- Run pgindent and the full tests, generate the patch with `git format-patch`, send it, and register it in the open commitfest.
- Answer the feedback and post a second version.
- Review another patch to offset your own.

### After that

Pick one area of the system and stay in it; depth is what makes reviews valuable. Keep reviewing even when you have patches of your own in flight. Consider applying to the hacker mentoring program, which pairs contributors with committers and calls for applications on pgsql-hackers once a year ([2026 call](https://www.postgresql.org/message-id/CA%2BTgmoZ3G1u0wSwKFSUkhxyYjpacsfsnzJVHd6L48bD7AisdsA%40mail.gmail.com)). Meeting people at a PostgreSQL conference or user group also makes list conversations easier; the project keeps an [events list](https://www.postgresql.org/about/events/).

## Resource directory

The wiki and the official documentation are the primary sources; the blogs and talks explain the unwritten parts. The links were collected in December 2026.

Some wiki pages lag behind current practice. Where they conflict with this list, follow the newer habit:

- **Patch format.** [Reviewing a Patch](https://wiki.postgresql.org/wiki/Reviewing_a_Patch) still asks for context diffs and [Working with Git](https://wiki.postgresql.org/wiki/Working_with_git) shows `git diff` and `patch -p1`. Current practice is `git format-patch` and `git am`.
- **CI.** [Continuous Integration](https://wiki.postgresql.org/wiki/Continuous_Integration) describes Cirrus CI, Travis and AppVeyor. CI has run on GitHub Actions since June 2026.
- **Build system.** The [Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ) predates Meson and mentions tools that are long gone, but its debugging and technical answers remain accurate.

### Process pages on the wiki

| Page | Use it for |
| --- | --- |
| [Development information](https://wiki.postgresql.org/wiki/Development_information) | The hub page for everything developer-facing. |
| [So, you want to be a developer?](https://wiki.postgresql.org/wiki/So,_you_want_to_be_a_developer%3F) | A short orientation for brand-new contributors. |
| [Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ) | Debugging techniques, tools, and answers to common internals questions. |
| [Mailing Lists](https://wiki.postgresql.org/wiki/Mailing_Lists) | List culture and email etiquette. |
| [Guide to reporting problems](https://wiki.postgresql.org/wiki/Guide_to_reporting_problems) | What to put in any problem report. |
| [Getting a stack trace on Linux/BSD](https://wiki.postgresql.org/wiki/Getting_a_stack_trace_of_a_running_PostgreSQL_backend_on_Linux/BSD) | gdb, core dumps, and `rr`. |
| [Reviewing a Patch](https://wiki.postgresql.org/wiki/Reviewing_a_Patch) | The review phases and how to send a review. |
| [Submitting a Patch](https://wiki.postgresql.org/wiki/Submitting_a_Patch) | Design first, what to include, why patches are returned. |
| [Creating Clean Patches](https://wiki.postgresql.org/wiki/Creating_Clean_Patches) | Removing noise from a diff. |
| [CommitFest](https://wiki.postgresql.org/wiki/CommitFest) and [Running a Commitfest](https://wiki.postgresql.org/wiki/Running_a_Commitfest) | What commitfests are and how they are managed. |
| [Cfbot](https://wiki.postgresql.org/wiki/Cfbot) | How the patch tester finds and tests your attachments. |
| [Committing checklist](https://wiki.postgresql.org/wiki/Committing_checklist) | What committers verify before pushing. |
| [Commit Message Guidance](https://wiki.postgresql.org/wiki/Commit_Message_Guidance) | Commit message layout and credit tags (a draft). |
| [Todo](https://wiki.postgresql.org/wiki/Todo) | Known ideas and their past discussions. Not a beginner task list. |
| [The PostgreSQL C Dialect](https://wiki.postgresql.org/wiki/The_PostgreSQL_C_Dialect) | How the project’s C differs from textbook C. |
| [Valgrind](https://wiki.postgresql.org/wiki/Valgrind) and [Profiling with perf](https://wiki.postgresql.org/wiki/Profiling_with_perf) | Memory-error and performance tooling. |
| [Regression test authoring](https://wiki.postgresql.org/wiki/Regression_test_authoring) | Writing tests that are stable across platforms. |

### Official documentation and policies

| Page | Use it for |
| --- | --- |
| [Bug Reporting Guidelines](https://www.postgresql.org/docs/current/bug-reporting.html) | What is a bug, what to report, where. |
| [Installation from Source Code](https://www.postgresql.org/docs/current/installation.html) | Requirements and both build systems. |
| [Regression Tests](https://www.postgresql.org/docs/current/regress.html) | Running and interpreting every test suite. |
| [PostgreSQL Coding Conventions](https://www.postgresql.org/docs/current/source.html) | Formatting, error reporting, message style, C rules. |
| [Overview of PostgreSQL Internals](https://www.postgresql.org/docs/current/overview.html) | The path of a query through the backend. |
| [Documentation guide](https://www.postgresql.org/docs/current/docguide.html) | Building and writing the docs. |
| [Developer Options](https://www.postgresql.org/docs/current/runtime-config-developer.html) | Settings meant for debugging, including `backtrace_functions`. |
| [Versioning policy](https://www.postgresql.org/support/versioning/) and [Roadmap](https://www.postgresql.org/developer/roadmap/) | Supported versions and release dates. |
| [Security](https://www.postgresql.org/support/security/) | Reporting vulnerabilities privately. |
| [Code of Conduct](https://www.postgresql.org/about/policies/coc/) | Expected behavior in all project spaces. |

### Sites and tools

| Tool | Use it for |
| --- | --- |
| [Mailing list archives](https://www.postgresql.org/list/) | Searching every thread; resending a message to yourself. |
| [Commitfest app](https://commitfest.postgresql.org/) | Finding patches to review and registering your own. |
| [cfbot](https://cfbot.cputube.org/) | CI results for every registered patch. |
| [Bug report form](https://www.postgresql.org/account/submitbug/) | Filing a numbered bug. |
| [Git repository](https://git.postgresql.org/) and [GitHub mirror](https://github.com/postgres/postgres) | The source. |
| [`src/tools/ci/README`](https://github.com/postgres/postgres/blob/master/src/tools/ci/README) | Enabling CI on your fork. |
| [Buildfarm](https://buildfarm.postgresql.org/) | Post-commit test results on many platforms. |
| [Doxygen](https://doxygen.postgresql.org/) | Browsing cross-referenced source. |
| [Coverage report](https://coverage.postgresql.org/) | Which lines the tests exercise. |

### Blogs and talks

| Resource | Why read or watch it |
| --- | --- |
| Robert Haas, [Posting Your Patch On pgsql-hackers](https://rhaas.blogspot.com/2024/08/posting-your-patch-on-pgsql-hackers.html) | How to write the email that goes with a patch. |
| Peter Eisentraut, [How to submit a patch by email, 2023 edition](https://peter.eisentraut.org/blog/2023/05/09/how-to-submit-a-patch-by-email-2023-edition) | `git format-patch` mechanics and attachment types. |
| Greg Sabino Mullane, [Understanding the Postgres Hackers Mailing List Language](https://www.crunchydata.com/blog/understanding-the-postgres-hackers-mailing-list) | A glossary of list jargon and acronyms. |
| Tomas Vondra, [Will Postgres development rely on mailing lists forever?](https://vondra.me/posts/will-postgres-rely-on-mailing-lists-forever/) | Why the project works by email, from a committer. |
| Melanie Plageman, Making your patch more committable ([video](https://www.youtube.com/watch?v=oXJbFy0JJkI), [slides](https://speakerdeck.com/melanieplageman/making-your-patch-more-committable)) | Turning a working patch into one a committer can push. |
| Michael Paquier, [PostgreSQL Hacker Tips](https://www.youtube.com/watch?v=hIBwLGLsqKI) | Daily workflow habits from a committer. |
| Andrey Borodin, [Walk-through of implementing a simple Postgres patch](https://www.youtube.com/watch?v=rihfAnd_leM) | One small patch followed from source to CI. |
| David Steele, [Reviewing PostgreSQL Patches for Fun and Profit](https://www.youtube.com/watch?v=FzNXFJ2-r0s) | A structured approach to review. |
| Amit Kapila, [A journey from PostgreSQL enthusiast to committer](https://www.youtube.com/watch?v=0RbnI-6xhGo) | What the long road looks like. |
| Elizabeth Christensen, [Open Source Contributions to Postgres](https://www.youtube.com/watch?v=ZtSgdgPzv4k) | Ways to contribute beyond code. |
| Supabase, [What is PostgreSQL commitfest and how to contribute](https://supabase.com/blog/postgresql-commitfest) | A newcomer-level walk through one commitfest submission (2022). |

### Internals

| Resource | Notes |
| --- | --- |
| [The Internals of PostgreSQL](https://www.interdb.jp/pg/index.html), Hironobu Suzuki | Free online book. |
| [PostgreSQL 14 Internals](https://edu.postgrespro.com/postgresql_internals-14_en.pdf), Egor Rogov | Free PDF. |
| [A Tour of PostgreSQL Internals](https://www.postgresql.org/files/developer/tour.pdf), Tom Lane | Short and foundational. |
| [Backend flowchart](https://www.postgresql.org/developer/backend/) | Clickable map of backend components. |
| [Internals presentations](https://momjian.us/main/presentations/internals.html), Bruce Momjian | Slide decks by topic. |
| [Awesome PostgreSQL hacking](https://github.com/pghacking/awesome) | Curated talks and papers by subsystem. |

### People and programs

| Where | What happens there |
| --- | --- |
| [PostgreSQL Hacking Discord](https://discord.gg/bx2G9KWyrY) | Chat for people learning to hack on PostgreSQL, started by Robert Haas alongside the mentoring program. |
| [PostgreSQL Hacking Workshop](https://github.com/pghacking/workshop) | Monthly: watch a recorded internals talk, then discuss it in a group. |
| Patch Review Workshop | Team-based review practice run by Paul Jungwirth around commitfests; announced on the lists. |
| Hacker mentoring program | One-to-one mentoring by committers, with an annual call for applications on pgsql-hackers. |
| `#postgresql` on Libera Chat (IRC) | Where many developers can be found, per the wiki. |
| [Events](https://www.postgresql.org/about/events/) | Conferences and user groups, including the developer-focused PGConf.dev. |

## Glossary

These are the terms a newcomer meets in the first month on the lists. Greg Sabino Mullane’s [list-language guide](https://www.crunchydata.com/blog/understanding-the-postgres-hackers-mailing-list) has many more, including the chat acronyms.

| Term | Meaning |
| --- | --- |
| +1 / -1 | Agreement or disagreement with a proposal. A signal, not a vote count. |
| ABI | Application binary interface: the struct layouts and function signatures that compiled extensions depend on. Must not change in minor releases. |
| Back-patch | Apply a fix to older supported branches as well as `master`. |
| Backend | The server process that handles one client connection. |
| Bikeshedding | Long argument over a minor detail such as a name. |
| Bitrot | A patch that no longer applies because `master` has moved on. |
| Buildfarm | Volunteer machines that build and test every branch after each commit. Each machine is an “animal” with an animal name. |
| Catversion | The catalog version number. It changes whenever the system catalogs change, and forces a fresh `initdb`. |
| CF, CFM | Commitfest; commitfest manager. |
| cfbot | The service that applies registered patches to `master` and runs CI on them. |
| Committer | Someone with push access to the repository. |
| contrib | Extensions and tools shipped in the core source tree. |
| Feature freeze | The date after which no new features enter the coming release, usually early April. |
| Footgun | A feature that makes it easy to hurt yourself. |
| GUC | A configuration parameter (“Grand Unified Configuration”). |
| Hackers | The developers, and the pgsql-hackers list. |
| HEAD, master, tip | The current development branch. |
| initdb | The program that creates a new database cluster; also the act of doing so. |
| Isolation test | A test that runs several sessions in a scripted interleaving to check concurrent behavior. |
| LGTM | Looks good to me. |
| Major / minor release | 19 is a major version with new features; 19.1 is a minor release with fixes only. |
| MVCC | Multiversion concurrency control: how readers and writers avoid blocking each other. |
| OID | Object identifier: the numeric key of a row in a system catalog. |
| Open item | A known problem that must be resolved before a release ships. |
| pgindent | The project’s code formatter. The whole tree is kept pgindent-clean. |
| Postmaster | The parent server process that accepts connections and starts backends. |
| Rebase | Re-create a patch on top of the current `master`. |
| Regression test | A SQL script whose output is compared with a stored expected file. |
| Relation | A table, index, sequence, view or similar object. |
| RMT | Release Management Team. |
| RfC | Ready for Committer. |
| RwF | Returned with Feedback. |
| SQLSTATE | The five-character standard error code attached to every error. |
| TAP test | A Perl test script that can start servers and run client programs. |
| TOAST | The mechanism that stores large field values out of line. |
| Tuple | A row version. |
| v3, 0001 | Patch version 3; first patch file in a series. |
| WAL | Write-ahead log: the record of changes used for crash recovery and replication. |
| WIP | Work in progress: posted for feedback on direction, not for commit. |
