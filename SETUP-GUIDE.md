# Setup guide — Bharat Phalswal GitHub portfolio

This package is designed to update your **existing** profile repository:
`https://github.com/BharatPhalswal/BharatPhalswal`

It does not create or require a second repository.

## Before changing anything

1. Open the existing repository on GitHub.
2. Download a ZIP of the current repository, or use GitHub Desktop to create a local backup copy.
3. In GitHub Desktop, select the existing `BharatPhalswal` repository and confirm its current branch and working tree are clean.
4. Keep the backup outside the repository folder.

## Apply the package with GitHub Desktop

1. Extract `BharatPhalswal-Ultimate-GitHub-Portfolio.zip`.
2. Open the extracted `BharatPhalswal-Portfolio` folder.
3. Copy its contents (including the hidden `.github` folder) into the local folder for your existing `BharatPhalswal` repository.
4. If Windows asks whether to merge folders, choose **Merge**. Review any file replacement prompts carefully.
5. Return to GitHub Desktop. Review every changed file in the Changes tab.
6. Confirm that `README.md` and `.github/workflows/snake.yml` are included.
7. Commit with a message such as `Refresh GitHub profile portfolio`.
8. Push the commit to the existing repository.

Do not create a new repository for this package.

## Enable the contribution snake workflow

1. Open the existing repository on GitHub.
2. Go to **Settings → Actions → General**.
3. Ensure Actions are enabled for the repository and that the workflow is permitted to run.
4. Go to **Settings → Actions → General → Workflow permissions**.
5. The workflow declares `contents: write`; ensure the repository policy permits that permission.
6. Open the **Actions** tab, select **Generate contribution snake**, and choose **Run workflow**.
7. Wait for the run to complete successfully.
8. Confirm that an `output` branch has been created and contains:
   - `github-snake.svg`
   - `github-snake-dark.svg`
9. Refresh the profile README. The snake images should load once the branch assets are published.

The scheduled run is configured for daily execution at 00:17 UTC. GitHub may delay scheduled workflows during periods of high load.

## Verify the profile

- Open `https://github.com/BharatPhalswal`.
- Check the hero banner, typing animation, skills, project links, and social links.
- Confirm the stats cards load. They rely on external services and may be temporarily unavailable.
- Open each featured repository and verify its current description and contents.
- Check the Actions tab for a successful snake workflow run.

## Important notes

- No changes are pushed by this package. You decide when to commit and push through GitHub Desktop.
- The profile page showed 13 public repositories at the time of preparation. The six repositories in the README were visible in the profile's popular-repositories section. Their detailed contents could not all be opened through the public inspection available during preparation.
- Repository descriptions and features are deliberately not invented. Update project summaries only after checking each repository's actual README and code.
- The contribution snake will not exist until the workflow runs successfully.
