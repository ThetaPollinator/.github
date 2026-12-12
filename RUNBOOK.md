# Org setup record

What exists, how it was wired, and what is left for a human to click.

## Done, 2026-12-12

| Step | Result |
|---|---|
| Org created | https://github.com/ThetaPollinator, id 368373217, Free plan, 2026-12-12 22:32 UTC |
| Profile fields | name `ThetaPollinator Research`, blog `https://www.thetapollinator.org`, twitter `thetapollinator`, email `thetapollinator@gmail.com`, description set |
| Profile page | this repo, `profile/README.md` renders at https://github.com/ThetaPollinator |
| Content repo moved | `bonesnasty/ThetaPollinator` transferred to the org, then renamed `tec-dashboards` |
| Membership | `bonesnasty` made a public org member so the People card shows |

An organization can only be created from the signed-in web UI. No REST or GraphQL endpoint creates one, and `POST /user/orgs` returns 404, so the org itself was a browser form. Everything after creation ran on the existing `gh` token (`repo`, `read:org`, `gist`). That was enough to create repos in the org, patch the org profile, transfer and rename the repo, and publish membership. `admin:org` turned out not to be required for any of it.

## Left for a human

- **Pin repositories.** GitHub exposes no pinned-repos API. On the org page, Customize pins, pin `tec-dashboards`.
- **Avatar.** No ThetaPollinator logo asset exists on this machine. The only `*logo*.png` found was `CoWork/SELENE BOT/Header logo.png`, which is not ThetaPollinator's. Upload a real one.
- **Invite contributors.** Org Settings, People, Invite member. Outside contributors who only send pull requests need no invite.

## Holding

- Followers: 0 at setup. Nothing to configure.
- Two-factor requirement: off. Turn it on before inviting anyone else.
- Discussions: on in `tec-dashboards`, off in `.github`.

## Verification commands

```bash
gh api /orgs/ThetaPollinator --jq '{login, name, blog, twitter_username, email, public_repos}'
gh api /orgs/ThetaPollinator/public_members --jq '.[].login'
gh api /repos/ThetaPollinator/.github/contents/profile/README.md --jq '.size'
gh repo view ThetaPollinator/tec-dashboards --json name,url,visibility,description
```
