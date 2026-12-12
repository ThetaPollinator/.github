# Finish the org setup

Everything below is blocked on one thing: an organization can only be created from a signed-in browser session, and the `gh` token has no `admin:org` scope. Nothing in GitHub's REST API creates an org.

## Step 1, create the org (one browser form, 60 seconds)

Go to https://github.com/account/organizations/new while signed in as bonesnasty.

- Organization account name: `ThetaPollinator`
- Contact email: your verified account email
- Plan: **Free**
- Owner: bonesnasty, automatically

The name is free as of 2026-12-12 (`GET /users/ThetaPollinator` returns 404).

## Step 2, grant the token org scope

```bash
gh auth refresh -h github.com -s admin:org
gh auth status   # expect: 'admin:org', 'gist', 'read:org', 'repo'
```

## Step 3, set the org profile fields

```bash
gh api -X PATCH /orgs/ThetaPollinator \
  -f name="ThetaPollinator Research" \
  -f description="Theta EdgeCloud dashboards, datasets and build notes. Measured versus modelled, labelled in the artifact." \
  -f blog="https://www.thetapollinator.org" \
  -f twitter_username="thetapollinator" \
  -f email="<org contact email>"
```

## Step 4, move the content repo under the org

```bash
gh repo transfer bonesnasty/ThetaPollinator ThetaPollinator --yes
gh repo rename tec-dashboards -R ThetaPollinator/ThetaPollinator --yes
cd "/c/Users/leepm/OneDrive/Documents/Desktop/DESKTOP/CoWork/THETAPOLLINATOR"
git remote set-url origin https://github.com/ThetaPollinator/tec-dashboards.git
git remote -v
```

Then fix the two hard-coded links that carry the old path:

- `.github/ISSUE_TEMPLATE/config.yml`, the security advisory URL
- `README.md`, the `git clone` line

## Step 5, publish the org page

```bash
cd "/c/Users/leepm/OneDrive/Documents/Desktop/DESKTOP/CoWork/THETAPOLLINATOR-ORG"
gh repo create ThetaPollinator/.github --public --source=. --remote=origin --push \
  --description "Org profile page for ThetaPollinator"
```

Verify: https://github.com/ThetaPollinator shows the profile README with the website and X handle.

## Step 6, verify, do not assume

```bash
gh api /orgs/ThetaPollinator --jq '{login, name, blog, twitter_username, email, description}'
gh api /orgs/ThetaPollinator/members --jq '.[].login'
gh api /repos/ThetaPollinator/.github/contents/profile/README.md --jq '.size'
gh repo view ThetaPollinator/tec-dashboards --json name,url,visibility,description
```

## Optional, after the page is live

- Pin `tec-dashboards` on the org page. GitHub does not expose a pinned-repos API, so this is a click in the org settings.
- Upload an avatar. No ThetaPollinator logo asset exists on this machine; the only `*logo*.png` found was `CoWork/SELENE BOT/Header logo.png`.
- Add contributors: Settings, People, Invite. Outside contributors who just send pull requests need no invite.
- Enable GitHub Pages on `tec-dashboards` only if a hosted mirror of a dashboard is wanted. The org page itself is the README, not Pages.
