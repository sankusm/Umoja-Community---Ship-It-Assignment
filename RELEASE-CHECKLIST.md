# Ship It — Release Checklist

## CI and repository
- [ ] CI workflow added through a PR
- [ ] CI passes on PR and `main`
- [ ] `main` requires PR review and passing CI
- [ ] Force-push and branch deletion protections enabled

## Hosting
- [ ] Render API deployed
- [ ] `/api/health` returns `{"status":"ok"}` (or documented project health response)
- [ ] Vercel web app deployed
- [ ] Vercel `/api/*` rewrite reaches Render
- [ ] Registration and sign-in work
- [ ] Render `WEB_URL` matches Vercel origin
- [ ] Production secrets are unique and stored only in provider environment settings

## Controlled release
- [ ] All module IDs verified from code
- [ ] All modules merged with flags off
- [ ] Events released and smoke-tested
- [ ] Learning released and smoke-tested
- [ ] Work released and smoke-tested
- [ ] Marketplace released and smoke-tested
- [ ] Security released and smoke-tested

## Evidence
- [ ] Full ecosystem journey completed with a fresh test account
- [ ] Screenshots/logs captured without exposing secrets or private data
- [ ] README, DEPLOYMENT, CONTRIBUTIONS updated
- [ ] README added to each module folder
- [ ] Demo rehearsed and timing checked
