# .github

## Entire session logs

The [reusable workflow](.github/workflows/entire.yml) maintains one comment on
pull requests with an `Entire-Checkpoint` commit trailer. Each entry links to
the commit on Entire and, when the checkpoint ref contains session IDs, to
the individual sessions. Removing the last checkpoint removes the comment.

For a repository mirrored on Entire, add `.github/workflows/entire.yml` with
the following content. Replace `COMMIT_SHA` with the full commit SHA of this
repository that you want to use.

```yaml
name: Entire session logs

on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  links:
    uses: QuantumSavory/.github/.github/workflows/entire.yml@COMMIT_SHA
```

The workflow uses the built-in GitHub token. It reads commit metadata without
checking out code or uploading transcripts. It skips fork and Dependabot
pull requests because their tokens normally cannot post comments.

To verify the integration, open a same-repository pull request with a published
checkpoint. Follow **View session** to its transcript, then rerun the job and
check that the comment URL stays the same.
