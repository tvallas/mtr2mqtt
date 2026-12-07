# Recovering a failed release

The Semantic Release workflow uses `GITHUB_TOKEN` with `contents: write` to
push release commits and tags. PyPI publishing uses the `pypi` environment
and OIDC. Manual runs are restricted to `master`.

Release runs check out current `master`, including all tags, rather than the
original event commit. This matters when an earlier attempt pushed a release
commit but failed before pushing its tag: rerunning from the old event commit
would fail Semantic Release's upstream check. Release concurrency remains
serialized, and Semantic Release still checks for upstream changes before pushing.

If the release commit exists on `master` but the version tag does not:

1. Inspect the failed job's Git error and verify the remote tag is absent.
2. Check the job's effective `GITHUB_TOKEN` permissions and applicable repository
   rules. Do not broaden permissions or bypass protection without evidence.
3. Run **Semantic Release** from the Actions page using **Run workflow** on
   `master`, or rerun a failed run that already uses this recovery configuration.
4. Verify the tag, GitHub release, PyPI publication, and downstream Docker job.

The original December 6, 2026 failure pushed release commit `d5fcc89` for
`0.13.4`, but GitHub rejected the tag with the generic message `(failed)`.
The job had `contents: write`, the tag was absent, and no active tag ruleset
was returned. The log does not establish why GitHub rejected the push.

Do not delete or force-update existing release tags. If the tag already exists
but publishing failed, inspect the failed publishing stage separately: rerunning
version calculation may report that the version is already released and skip
publication. The manual trigger is not a general repair for that case.
