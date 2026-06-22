# gh_data_collector

A set of scripts for building a SWE-bench-like dataset from GitHub pull requests:

1. collect lists of popular repositories by language;
2. collect merged PRs with issue/problem statements and diffs;
3. keep only repositories with permissive licenses;
4. filter PRs by the licensed repository allowlist;
5. apply final quality filters for benchmark instances.

All commands below assume they are run from the repository root:

```bash
cd /Users/ibragim-bad/Documents/rebench_gh_api
```

## Setup

A GitHub token is required:

```bash
export GITHUB_TOKEN=<your_github_token>
```

Python dependencies:

```bash
python3 -m pip install requests unidiff pandas
```

`requests` is required. `unidiff` is used for more reliable PR diff splitting into `patch` and `test_patch`. `pandas` is only needed when CSV export is used in `fetch_prs.py`.

## Recommended Pipeline

Example for one language:

```bash
python3 fetch_repos.py \
  --language Rust \
  --created-after 2016-01-01 \
  --min-stars 100 \
  --days-back 3 \
  --output rust_repos_100_stars.txt

python3 fetch_prs.py \
  --repos-file rust_repos_100_stars.txt \
  --start-date 2026-05-15 \
  --end-date 2026-06-15 \
  --progress-jsonl new_prs_rust.jsonl \
  --done-repos-file new_prs_rust.repos_done \
  --repo-status-jsonl new_prs_rust.repo_status.jsonl \
  --workers 6

python3 filter_repos_by_license.py \
  --repos-file rust_repos_100_stars.txt \
  --output permissive_filtered_2026-06-18/rust_repos_100_stars_permissive.txt \
  --license-policy permissive-only \
  --workers 4

python3 filter_prs_by_repo_allowlist.py \
  --input new_prs_rust.jsonl \
  --allowlist permissive_filtered_2026-06-18/rust_repos_100_stars_permissive.txt \
  --output permissive_filtered_2026-06-18/new_prs_rust_permissive.jsonl

python3 filter_prs_output.py \
  permissive_filtered_2026-06-18/new_prs_rust_permissive.jsonl
```

The final file after the last command will be:

```text
permissive_filtered_2026-06-18/new_prs_rust_permissive_upd.jsonl
```

## `run.sh`

Batch wrapper for the initial repository list and PR JSONL collection.

The script currently includes these languages:

```text
TypeScript
Java
Rust
Go
```

And these parameters:

```text
START_DATE=2026-05-15
END_DATE=2026-06-15
CREATED_AFTER=2016-01-01
MIN_STARS=100
DAYS_BACK=3
WORKERS=6
```

Run it with:

```bash
bash run.sh
```

What it does:

- skips `fetch_repos.py` if `<lang>_repos_100_stars.txt` already exists and is non-empty;
- otherwise collects repositories with `fetch_repos.py`;
- then runs `fetch_prs.py` and writes:
  - `new_prs_<lang>.jsonl`
  - `new_prs_<lang>.repos_done`
  - `new_prs_<lang>.repo_status.jsonl`

Note: Python is not currently included in `run.sh`; run it separately or add it to the `languages` array.

## `fetch_repos.py`

Collects GitHub repositories by language, stars, activity, and creation date.

Example:

```bash
python3 fetch_repos.py \
  --language TypeScript \
  --created-after 2016-01-01 \
  --min-stars 100 \
  --days-back 3 \
  --output typescript_repos_100_stars.txt
```

Key arguments:

- `--language`: GitHub search language, for example `Python`, `Java`, or `Go`.
- `--min-stars`: minimum number of stars, default `100`.
- `--days-back`: repository must have push activity within the last N days, default `30`.
- `--created-after`: keep only repositories created after a `YYYY-MM-DD` date.
- `--page-size`: GraphQL page size, max `100`.
- `--output`: output path for the repository list.
- `--token-env`: environment variable containing the GitHub token, default `GITHUB_TOKEN`.

Output format:

```text
owner/repo<TAB>stars<TAB>pushed_at<TAB>url
```

Downstream scripts use only the first whitespace-separated token, which is `owner/repo`.

## `fetch_prs.py`

Collects merged PRs from a repository list for a given date window. For each PR, it stores the issue/problem statement, metadata, base commit, code patch, and test patch.

Example:

```bash
python3 fetch_prs.py \
  --repos-file typescript_repos_100_stars.txt \
  --start-date 2026-05-15 \
  --end-date 2026-06-15 \
  --progress-jsonl new_prs_typescript.jsonl \
  --done-repos-file new_prs_typescript.repos_done \
  --repo-status-jsonl new_prs_typescript.repo_status.jsonl \
  --workers 6
```

Key arguments:

- `--repos-file`: input repository list, one repository per line.
- `--start-date`: inclusive start date, `YYYY-MM-DD`.
- `--end-date`: inclusive end date, `YYYY-MM-DD`.
- `--progress-jsonl`: crash-safe JSONL log. This is usually the primary output.
- `--output-jsonl`: optional final export. If omitted, the name is derived from `--repos-file` and `--end-date`.
- `--output-csv`: optional flattened CSV export.
- `--done-repos-file`: checkpoint file for fully processed repositories.
- `--repo-status-jsonl`: per-repository status, including zero-row repositories.
- `--workers`: repository-level parallelism.
- `--include-bots`: do not filter out bot-authored PRs.
- `--include-dependency-prs`: do not filter out dependency-update PRs.
- `--token-env`: environment variable containing the GitHub token.

Key JSONL output fields:

- `repo`
- `pull_number`
- `pr_title`
- `pr_description`
- `pr_url`
- `created_at`
- `base_commit`
- `patch`
- `test_patch`
- `issue_number`
- `problem_statement`
- `instance_id`
- `meta`

`patch` and `test_patch` are split by a path heuristic: test paths matching `test`, `tests`, `testing`, or `e2e` go into `test_patch`.

## `filter_repos_by_license.py`

Deduplicates the repository list, fetches license metadata through GitHub GraphQL, and keeps only repositories that satisfy the selected license policy.

For benchmark collection, the strict `permissive-only` mode is usually the right choice:

```bash
python3 filter_repos_by_license.py \
  --repos-file typescript_repos_100_stars.txt \
  --output permissive_filtered_2026-06-18/typescript_repos_100_stars_permissive.txt \
  --license-policy permissive-only \
  --workers 4
```

Key arguments:

- `--repos-file`: input repository list. Supports `owner/repo`, GitHub URLs, and `git@github.com:owner/repo.git`.
- `--output`: output allowlist with accepted repository slugs.
- `--rejected-jsonl`: rejected repository report. Default: `<output>_rejected.jsonl`.
- `--progress-jsonl`: resumable progress file. Default: `<output>_progress.jsonl`.
- `--workers`: number of parallel requests.
- `--license-policy`: `permissive-only` or `deny-known-restrictive`.
- `--allow-spdx`: add an SPDX id to the allowlist.
- `--deny-spdx`: add an SPDX id to the denylist.
- `--allow-missing-license`: allow missing or unknown licenses.
- `--allow-archived`: allow archived repositories.
- `--allow-disabled`: allow disabled repositories.

The default permissive allowlist includes, among others:

```text
MIT
Apache-2.0
BSD-2-Clause
BSD-3-Clause
ISC
0BSD
Unlicense
CC0-1.0
Zlib
```

Default behavior without additional flags:

- missing or unknown licenses are rejected;
- archived repositories are rejected;
- disabled repositories are rejected;
- known restrictive or copyleft licenses are rejected.

Outputs:

- `<lang>_repos_100_stars_permissive.txt`: allowlist of accepted repositories.
- `<lang>_repos_100_stars_permissive_rejected.jsonl`: rejection reasons.
- `<lang>_repos_100_stars_permissive_progress.jsonl`: resumable metadata cache.

## `filter_prs_by_repo_allowlist.py`

Filters PR JSONL records by an allowed repository list. Use it after license filtering.

Example:

```bash
python3 filter_prs_by_repo_allowlist.py \
  --input new_prs_typescript.jsonl \
  --allowlist permissive_filtered_2026-06-18/typescript_repos_100_stars_permissive.txt \
  --output permissive_filtered_2026-06-18/new_prs_typescript_permissive.jsonl
```

Arguments:

- `--input`: PR JSONL from `fetch_prs.py`.
- `--allowlist`: text file with accepted `owner/repo` entries.
- `--output`: filtered PR JSONL.

The script keeps only rows where `record["repo"]` is present in the allowlist.

## `filter_prs_output.py`

Final filter for benchmark instances. It rewrites `instance_id` into this format:

```text
owner__repo-pull_number
```

It writes output next to the input file, adding `_upd` before the extension.

Example:

```bash
python3 filter_prs_output.py \
  permissive_filtered_2026-06-18/new_prs_typescript_permissive.jsonl
```

Output:

```text
permissive_filtered_2026-06-18/new_prs_typescript_permissive_upd.jsonl
```

Default filters:

- the PR is linked to at most one unique `issue_number`;
- `meta.num_modified_files <= 15`;
- `patch` changes at least `--min-source-files 1` supported source file;
- `test_patch` changes at least `--min-test-files 1` supported source/test file;
- `patch` adds at least `--min-added-lines 5` lines;
- `len(patch) < 100000`;
- `len(test_patch) < 100000`;
- `len(problem_statement) < 100000`;
- `patch` does not add inline tests inside non-test source files.

Supported source suffixes:

```text
.py
.pyi
.java
.ts
.tsx
.mts
.cts
.rs
.go
```

Arguments:

- `input_file`: PR JSONL.
- `--min-source-files`: minimum source files in `patch`, default `1`.
- `--min-test-files`: minimum source files in `test_patch`, default `1`.
- `--min-added-lines`: minimum added lines in `patch`, default `5`.

### Inline-Test Rule

Inline tests inside the gold `patch` are undesirable for a SWE-bench-like dataset because they remain part of the solution patch instead of hidden evaluation tests. Such instances are rejected.

The heuristic searches for added test markers in regular source files:

- Python: `def test_*`, `class Test*`, `pytest.`, `unittest.`
- Java: `@Test`, `class *Test`, `void test*`
- TypeScript: `describe(...)`, `it(...)`, `test(...)`
- Rust: `#[cfg(test)]`, `#[test]`, `#[tokio::test]`, `mod tests`, `fn test*`
- Go: `func Test*`, `func Benchmark*`, `func Example*`

Files that already look like test paths are not treated as inline tests:

```text
tests/...
src/test/...
*_test.go
*.test.ts
*.spec.ts
```

## Combining Final Files

After final filtering, language-specific files can be combined into one JSONL file. The current combined file is:

```text
/Users/ibragim-bad/Documents/rebench_gh_api/permissive_filtered_2026-06-18/rebench_permissive_final_dataset.jsonl
```

It was built from:

```text
new_prs_typescript_permissive_upd.jsonl
new_prs_java_permissive_upd.jsonl
new_prs_rust_permissive_upd.jsonl
new_prs_go_permissive_upd.jsonl
new_prs_python_permissive_upd.jsonl
```

Each merged record was given this field:

```text
source_language
```

Summary:

```text
permissive_filtered_2026-06-18/rebench_permissive_final_dataset_summary.json
```

## Current Final Dataset Counts

The latest combined dataset:

```text
permissive_filtered_2026-06-18/rebench_permissive_final_dataset.jsonl
```

Contains `8576` rows:

```text
typescript  2500
java         807
rust        1314
go          2284
python      1671
```

There were no duplicate `instance_id` values at the time of collection.
