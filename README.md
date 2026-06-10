# joininfinite-training-data

Versioned, auditable training data for Infinite catalog expansion.

This directory is the **Git submodule** mount point for the dedicated repository:

**https://github.com/alen6901/joininfinite-training-data**

## Layout

```
training-data/
  manifest.json                 # Store version + last run metadata
  unknown-products/latest.json  # Low-confidence product queue
  feedback/latest.json          # Helpful / not helpful signals
  candidates/latest.json        # Auto-generated catalog candidates
  recommendation-graph/latest.json
  catalog-health/
    latest.json
    reports/YYYY-MM-DD.md
  telemetry/snapshots/YYYY-MM-DD.json
  proposals/YYYY-MM-DD.json   # Nightly PR payload (review here)
  approved/                     # Human-approved promotion records
```

## Nightly GitOps flow

1. GitHub Action runs `npm run training-data:nightly` in the Infinite repo
2. Telemetry is collected from catalog expansion + catalog health
3. Proposals are written under `proposals/`
4. Changes are pushed to **joininfinite-training-data** and a PR is opened automatically

## Human review

Review nightly PRs in the training-data repository:

- **Approve** product candidates → set `"status": "approved"` in the proposal JSON
- **Reject** low-confidence entries → `"status": "rejected"`
- Merge the PR after review

Production promotion (Infinite monorepo only):

```bash
cd infinite
TRAINING_DATA_PROPOSAL_PATH=../training-data/proposals/YYYY-MM-DD.json npm run training-data:promote
```

## Submodule bootstrap

When the remote repository exists:

```bash
git submodule add https://github.com/alen6901/joininfinite-training-data.git training-data
git submodule update --init --recursive
```

Until the remote is initialized, this directory is vendored in the Infinite monorepo as the bootstrap seed.
