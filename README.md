# Stelic Weekly To-Do (GitHub storage)

The page runs on Vercel and saves every change to a `data.json` file in a GitHub repo, so the same link shows the same tasks in any browser or on any computer.

## Files

- `index.html`: the to-do page
- `api/data.js`: Vercel function that reads and writes `data.json` in GitHub

## Setup

1. **Create the data repo.** Make a new private GitHub repo, for example `stelic-todo-data`. Leave it empty or add a README. `data.json` is created on the first save.
   Keep it separate from the app repo, so each save does not trigger a new Vercel deployment.

2. **Create the app repo.** Make a repo such as `stelic-weekly-todo`, push `index.html` and the `api` folder to it, then import it in Vercel (Add New > Project). No build settings are needed.

3. **Create a GitHub token.** GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
   - Repository access: Only select repositories > the data repo
   - Permissions: Contents > Read and write
   - Set an expiration date and note it so you can renew it
   - If the repo belongs to a GitHub organization, an org owner may need to approve the token.

4. **Add environment variables in Vercel** (Project > Settings > Environment Variables):

   | Name | Value |
   | --- | --- |
   | `GITHUB_TOKEN` | the token from step 3 |
   | `GITHUB_REPO` | `owner/name` of the data repo, e.g. `Sivakalyan-Stelic/stelic-todo-data` |
   | `APP_PASSWORD` | a password for the page (recommended; without it anyone with the link can read and change the tasks) |
   | `GITHUB_BRANCH` | optional, default `main` |
   | `DATA_PATH` | optional, default `data.json` |

   Redeploy after adding them (Deployments > ... > Redeploy).

5. **Open the Vercel link** and enter the password. The bar at the top shows "Saved to GitHub at [time]" after each change.

## Moving your current tasks

In the old version, open "Repeating tasks and data" and press Copy JSON. In the Vercel version, paste it into the same box and press Load. It saves to GitHub right away.

## How saving works

- Changes are grouped and saved about a second after you stop typing. Each save is one commit in the data repo, so the repo history doubles as a backup and you can restore any earlier version.
- If two people save at the same moment, the last save wins. Fine for one person; for a team, a database is the better next step.
- Opened from your computer instead of Vercel, the page falls back to the browser and the local data.json option.
