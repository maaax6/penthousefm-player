# Decisions

One entry per lasting decision: date, what was decided, why. Newest at the bottom.

- **2026-12-21 · Git is the shared workspace.** Agents work on their own branches and open PRs; another agent reviews;
  Max merges. Why: local shared folders let agents overwrite each other's work, and PRs give Max one place to see and
  approve every change.
- **2026-12-21 · Code in a private repo, downloads in a public one.** Source lives in private `maaax6/penthousefm-studio`;
  `maaax6/penthousefm-player` stays public for the player's releases. Why: GitHub only serves release downloads from
  public repos, and every installed player checks that repo for updates.
