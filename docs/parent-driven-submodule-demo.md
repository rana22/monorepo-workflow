# Parent-driven submodule tracking demo

The public parent repo tracks independent Python-backend and React-frontend
repos as Git submodules. This demo uses `demo/integration-base` as the parent
PR base and `demo/FEATURE-1` as the shared feature branch. Each child has a
`demo/base` integration branch. It does not change `main`.

## Required GitHub App settings

- The private GitHub App is owned by `@rana22`, installed only on
  `rana22/monorepo-workflow`, with **Contents: read and write** permission.
- Each child repository needs the `SYNC_APP_ID` Actions variable and the
  `SYNC_APP_KEY` Actions secret. `SYNC_APP_KEY` is the App private key PEM;
  paste it into GitHub Settings, never into a file or chat.
- The parent's `demo/integration-base` has an active ruleset requiring a pull
  request and the `child-status` check before the parent PR can merge.
- The app token's contents-write permission is not inherently restricted to
  a branch. Use a disposable demo app/repositories or restrict the app via a
  parent-branch ruleset; do not grant the app a bypass.

## Workflow

1. Publish child base and feature branches, then parent base and feature
   branches.
2. Open the parent PR first from `demo/FEATURE-1` into
   `demo/integration-base`.
3. Open one child PR per app from `demo/FEATURE-1` into `demo/base`.
4. Merge either child PR. Its workflow calls the parent reusable workflow,
   verifies the open parent PR still records the child's exact PR-head SHA,
   then advances the parent gitlink to the child merge commit.
5. The parent PR check reruns. The merged app should read **Merged and
   recorded**; the other child remains **Open; in sync**, so the parent check
   remains blocked.
6. Merge the remaining child PR. The bot advances the other gitlink, and the
   parent check passes once both child merges are recorded.
7. Merge the parent PR with a merge commit. The feature's integration commits
   remain visible on the parent branch.

The workflow deliberately refuses to overwrite a parent pointer if it no
longer matches the child PR head. Review conflicts manually. No child PR is
automatically merged by these workflows.
