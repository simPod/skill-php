---
name: gitlab
description:
  Creates GitLab merge requests with squash on merge explicitly enabled and
  verified. Use when opening or publishing a GitLab MR, falling back to Git push
  options, or checking an MR's squash setting.
---

# GitLab merge requests

Run `glab` from the target project's checkout with an authenticated GitLab
account. Use `jq` to check the saved MR setting. Confirm the source and target
branches and check for an existing open MR before creating one.

## Set squash explicitly

Enable squash on merge for new MRs unless the user or project instructions
specify otherwise. GitLab's **Encourage** setting selects squash by default, but
the saved MR can still have it off. If the project prohibits squash, respect
that policy and report it. Do not change project settings to enable it.

Prefer `glab mr create`. Use the intended source branch, target branch, title,
and description:

```sh
glab mr create --source-branch "$source_branch" \
  --target-branch "$target_branch" --title "$title" \
  --description "$description" --squash-before-merge=true \
  --remove-source-branch --yes
```

If creation fails and Git push is an appropriate fallback, first check whether
GitLab already created the MR. If it did not, include `merge_request.squash` in
the push options:

```sh
git push -o merge_request.create \
  -o "merge_request.target=$target_branch" \
  -o "merge_request.title=$title" \
  -o "merge_request.description=$push_description" \
  -o merge_request.squash \
  -o merge_request.remove_source_branch \
  "$remote" "HEAD:refs/heads/$source_branch"
```

For `push_description`, use `\n` escapes in place of literal newlines.

## Verify the saved setting

Use the full URL returned by GitLab. Read back the effective setting after
creation, regardless of which command created the MR:

```sh
glab mr view "$mr_url" --output=json | jq -e '.squash_on_merge == true'
```

If squash is off on the MR you created and the project permits it, correct the
setting and repeat the check:

```sh
glab mr update "$mr_url" --squash-before-merge=true
```

If the read fails or the setting still cannot be confirmed, report that rather
than treating the creation flag or project default as proof. When asked only to
check an existing MR, report its setting without changing it. Enabling squash
does not merge the MR.
