# Legacy GitHub mirror

A website migrated from the previous Webdev tools may still mirror to the user's own GitHub
repository. That mirror is not the canonical repository: the checkpoint is still the normal
`origin/main` push in [Git/checkpoints](git-checkpoints.md). Read `webdev.config` GET `env` once
before the first checkpoint in a
conversation. It shows `MANUS_GITHUB_MIRROR_REPO` (`owner/name`) and `MANUS_GITHUB_MIRROR_STATUS`
with their values; every other value, including the mirror URL, is redacted.

- **Neither `MANUS_GITHUB_MIRROR_STATUS` nor `MANUS_GITHUB_MIRROR_URL`:** the project has no
  mirror, or its repository is now the GitHub canonical. Do not push to or create one.
- **`connected`, or no status but `MANUS_GITHUB_MIRROR_URL` is listed:** the environment has
  `MANUS_GITHUB_MIRROR_URL` and
  `MANUS_GITHUB_MIRROR_BRANCH`. After each checkpoint push, run
  `git push "$MANUS_GITHUB_MIRROR_URL" HEAD:"$MANUS_GITHUB_MIRROR_BRANCH"` from `project_dir`
  so the mirror stays current. In Local First (Studio), run that push through
  `webdev.manus_git`: the Host expands the variables from the current project environment for
  each command, and the push mirrors the Managed Git `HEAD` that was just checkpointed rather
  than the user's own repository.
- **`reconnect_required`:** the Manus GitHub App can no longer access the repository, so the
  platform supplies no mirror URL. Save the checkpoint as usual and do not attempt the mirror
  push. In the same reply, tell the user that the change is saved in Manus but did not sync to
  the GitHub repository named by `MANUS_GITHUB_MIRROR_REPO`. Ask the project owner to open
  Manus **Connectors**, reconnect GitHub, and grant the Manus GitHub App access to that
  repository. Say this once per conversation, and again only when the user asks about GitHub.
  Only the user can fix this authorization: do not debug it, inspect tokens, or try other
  credentials. Do not create a repository, connect a different one, or change the canonical
  repository.
  When the user says the authorization is done, read GET `env` again, wait for
  `runtime_sync: applied`, and push the mirror if the status is now `connected`.

The URL carries a short-lived repository token. On an authentication failure (HTTP 401,
`Authentication failed`, `Invalid username or password`), call `webdev.config` with GET `env`,
wait for `runtime_sync: applied`, then retry the push once in a new command. If the retry also
fails with an authentication or access error (HTTP 401 or 403, `Repository not found`,
`Permission to ... denied`), or the status is now `reconnect_required`, follow the
`reconnect_required` rule. If the push is rejected as non-fast-forward, the mirror has changes
made on GitHub: never force-push or rewrite its history; tell the user the mirror has diverged
and pull only when they ask
(`git pull "$MANUS_GITHUB_MIRROR_URL" "$MANUS_GITHUB_MIRROR_BRANCH"`, preserving both sides).
Never print the URL or its token, never store it in Git config or remotes, and do not use a
stale `user_github` remote left by the previous tools.
