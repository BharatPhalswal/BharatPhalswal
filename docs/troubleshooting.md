# Troubleshooting

## The banner does not appear

- Confirm `assets/banners/profile-banner.svg` was committed.
- Check the relative path and exact capitalization.
- Open the SVG directly in the repository to confirm it renders.

## The snake image is missing

- Open the Actions tab and inspect the latest workflow run.
- Confirm Actions are enabled.
- Confirm the repository permits the workflow's `contents: write` permission.
- Confirm the `output` branch exists and contains both SVG files.
- The README image URLs point to the `output` branch, not the default branch.

## Stats cards do not load

The stats, streak, and activity cards use external services. They can be rate-limited or temporarily unavailable. This does not mean the GitHub repository or README is broken.

## GitHub Desktop does not show `.github`

Some file explorers hide dot-prefixed folders. Enable hidden items in File Explorer and ensure `.github/workflows/snake.yml` is copied.

## Push is rejected

Fetch the latest changes in GitHub Desktop, review any remote commits, resolve conflicts carefully, and then push again. Do not force-push over existing work.
