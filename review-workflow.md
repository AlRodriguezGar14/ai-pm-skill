# Local AI code review, with optional GitHub comments

Use the local review UI as the discussion space while the agent and you iterate. Publish only comments that are useful to PR reviewers. Posting to GitHub is a separate, intentional step; a local annotation does not automatically become a PR comment.

## tuicr

tuicr is the more direct choice when you want to publish a local review: it saves review sessions and can submit inline comments to GitHub.

1. Open the diff or PR:

   ```sh
   tuicr -r main..HEAD
   # or, for a GitHub PR:
   tuicr pr 123
   ```

2. Ask your coding agent to use the tuicr review workflow/skill to inspect the active session and add findings as line comments. The agent can use `tuicr review add` for an explicitly agent-authored finding. You can add your own notes with `c` in the TUI.

3. Read and discuss the comments before publishing. The agent can retrieve the saved notes with:

   ```sh
   tuicr review list --repo .
   tuicr review comments --repo . --session <session-slug>
   ```

   Ask the agent to address your comments, then review the updated diff and comments again.

4. When you are satisfied, run `:submit` in tuicr and choose the GitHub review action. This publishes the pending review comments to the PR. Do not submit if the session also contains private notes you do not want on GitHub; remove or move those notes first.

## Hunk

Hunk gives a review-first UI with inline agent notes and live session controls. It can open a PR diff with `hunk gh pr 123` (private repos need a suitable `GH_TOKEN` or `GITHUB_TOKEN`). Hunk's GitHub PR integration fetches diffs; it does not provide tuicr-style submission of local annotations as a GitHub review. Use GitHub CLI to publish selected notes after reviewing them.

1. Open the branch diff or PR:

   ```sh
   hunk diff main...HEAD
   # or:
   hunk gh pr 123
   ```

2. Ask your agent to use Hunk's review skill and inspect the live session. The agent can add inline findings with `hunk session comment add`, for example:

   ```sh
   hunk session comment add --repo . \
     --file src/example.ts --new-line 42 \
     --summary "This branch can be empty; handle that case before indexing."
   ```

   You can add your own comment in the TUI with `c`; the agent can read the live comments with `hunk session comment list --repo .`. It can reply to an existing comment by ID:

   ```sh
   hunk session comment add --repo . \
     --reply-to <comment-id> \
     --summary "Handled in the latest revision."
   ```

3. Keep the Hunk session open while discussing the notes. Hunk comments are tied to the live review session; save any notes you need to keep elsewhere before closing it. In particular, do not assume that comments will be present in a newly opened session.

4. To publish a selected annotation, first verify the PR number, file, line, and current head commit. Then post an inline comment with GitHub CLI:

   ```sh
   OWNER=your-owner
   REPO=your-repo
   PR=123
   HEAD=$(gh pr view "$PR" --repo "$OWNER/$REPO" --json headRefOid --jq .headRefOid)

   gh api "repos/$OWNER/$REPO/pulls/$PR/comments" \
     -f body='Reviewed locally in Hunk: <approved comment text>' \
     -f commit_id="$HEAD" \
     -f path='src/example.ts' \
     -F line=42 \
     -f side=RIGHT
   ```

   Repeat only for notes you have chosen to share. Check the returned comment URL or refresh the PR to confirm it landed on the intended line. `jq` is not required for this manual flow; `gh` is. For automation, export the Hunk session comments as JSON and carefully map each anchor to GitHub's current diff lines before posting. Do not blindly send every local comment.

## Suggested review loop

1. Let the agent annotate the code with specific findings and rationale.
2. Read the comments in the TUI, ask questions, and add corrections or replies.
3. Have the agent address the discussion in code and update its notes.
4. Re-review the resulting diff.
5. Publish only the approved comments that help other PR reviewers: use tuicr's `:submit`, or post selected Hunk annotations with `gh api`.

Keep unapproved drafts local. For Hunk, copy or export any notes you want to retain before closing the session.

## References

- [tuicr README](https://github.com/agavra/tuicr#readme)
- [tuicr agent skill](https://github.com/agavra/tuicr/blob/main/skills/tuicr/SKILL.md)
- [Hunk README](https://github.com/modem-dev/hunk#readme)
- [Hunk agent workflows](https://github.com/modem-dev/hunk/blob/main/docs/agent-workflows.md)
- [GitHub REST API: pull request review comments](https://docs.github.com/en/rest/pulls/comments)
