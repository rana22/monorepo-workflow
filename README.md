# Monorepo workflow demo

The parent repository records the exact commits of two independent repositories:
`apps/backend` (a Python JSON endpoint) and `apps/frontend` (a React client).

```sh
git clone --recurse-submodules https://github.com/rana22/monorepo-workflow.git
cd monorepo-workflow
python3 apps/backend/server.py
```

In another terminal:

```sh
cd apps/frontend
npm ci
npm run dev
```

Open the address printed by Vite. Its development proxy forwards `/api/status`
to the Python server at `127.0.0.1:8000`.

## PR tracking experiment

Create one same-named feature branch in the parent and both children. Commit in
the children first, then commit the changed submodule pointers in the parent.
Link both child PRs from the parent PR. Merge one child while leaving the other
open to test the partial-merge state. Record the merged child's merge SHA while
the open child remains pinned to its feature head.

Automatic write-back can be added with a dedicated private GitHub App installed
only on this parent, with repository Contents read/write and webhooks disabled.
Store the App ID as an Actions variable and the generated private key as an
Actions secret in each child once the merge workflows are ready. Keep the key
out of all repository files. A public repository does not require a public App.
