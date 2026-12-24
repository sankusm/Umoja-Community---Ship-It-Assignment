# Deployment Record

> Complete this document with the exact actions, values that are safe to disclose, and real problems encountered. Never paste secret values, tokens, passwords, database credentials, or private webhook signing secrets.

## 1. Pre-deployment checks
- [ ] Confirm `main` builds locally.
- [ ] Confirm tests cover module permissions, validation, duplicate requests/webhooks, and other risky rules.
- [ ] Confirm all modules default to disabled.
- [ ] Confirm `/api/health` is implemented and returns a healthy response.
- [ ] Confirm frontend API calls use the relative `/api` path.
- [ ] Confirm no secrets are committed.

## 2. GitHub CI and branch protection
1. Add `.github/workflows/ci.yml` in a pull request.
2. Open **Actions** and verify the workflow passes on the PR.
3. In repository **Settings → Branches** (or Rulesets), create a rule for `main`.
4. Require pull requests before merging.
5. Require the CI status check before merging.
6. Block force pushes and deletion of `main`.
7. Record the rule name and required status-check name here: `[fill in]`.

## 3. Render API
- Service name: `[fill in]`
- Repository: `[fill in]`
- Root directory: `apps/api` (verify against actual repository)
- Build command: `npm install && npm run build` (verify scripts)
- Start command: `npm run start:prod` (verify scripts)
- Health check: `/api/health`
- Environment variables configured (names only):
  - `NODE_ENV`
  - `DATABASE_URL`
  - `JWT_SECRET` (new production secret)
  - `WEB_URL`
  - `ENABLED_MODULES` (initially empty)
  - Any other required production variables: `[list names only]`
- Health check result: `[status, date, and evidence]`

## 4. Vercel web app
- Project: `[fill in]`
- Root directory: `apps/web` (verify against actual repository)
- Install/build commands: `[record exact commands]`
- `VITE_ENABLED_MODULES`: initially empty
- Rewrite: `/api/:path*` → `https://YOUR-API-SERVICE.onrender.com/api/:path*`
- Production URL: `[fill in]`
- Signup/sign-in smoke test: `[pass/fail and evidence]`

Set `WEB_URL` in Render to the final Vercel origin. Check CORS allows that exact origin.

## 5. Feature-flag release log
Use the exact IDs defined in the source code. Do not assume display names are the IDs.

| Order | Module | API flag enabled | Web flag enabled | Live flow passed | Evidence / notes |
|---|---|---|---|---|---|
| 1 | Events | [ ] | [ ] | [ ] | |
| 2 | Learning | [ ] | [ ] | [ ] | |
| 3 | Work | [ ] | [ ] | [ ] | |
| 4 | Marketplace | [ ] | [ ] | [ ] | |
| 5 | Security | [ ] | [ ] | [ ] | |

If a module fails, turn its flag off, fix it on a branch, add a regression test, and repeat the release.

## 6. Paystack test setup (Marketplace)
- [ ] Use Paystack test mode only.
- [ ] Configure the provider webhook URL to the deployed API endpoint specified by the implementation.
- [ ] Configure the webhook signing secret in the API environment; never put it in the web app.
- [ ] Verify webhook signature validation.
- [ ] Verify duplicate webhook delivery is idempotent.
- [ ] Use provider-approved test payment details only.
- [ ] Confirm order state and seller notification after the verified webhook.

## 7. Live ecosystem journey evidence
| Step | Expected result | Pass? | Evidence |
|---|---|---|---|
| Sign up, join community, add profile skills | Core profile is saved | [ ] | |
| RSVP to an event | RSVP saved and notification created | [ ] | |
| Complete course | Completion updates profile with verified skill | [ ] | |
| Post/find a gig | Match ranking uses verified skills | [ ] | |
| Test purchase | Verified webhook updates order and notifies seller | [ ] | |
| Submit anonymous report | Case code can retrieve status without exposing reporter identity | [ ] | |
| Officer/admin review | Authorized officer sees case; audit log records admin action | [ ] | |

Use a fresh test account and test data. Do not expose real people's private information in screenshots or the demo.

## 8. Problems and fixes
| Date | Problem | Root cause | Fix | Regression test / evidence |
|---|---|---|---|---|
| [date] | [describe] | [cause] | [fix] | [test/link] |

## 9. Rollback procedure
1. Remove the affected module ID from `VITE_ENABLED_MODULES` and redeploy the web app.
2. Remove the same ID from `ENABLED_MODULES` in Render and restart/redeploy the API.
3. Confirm the module routes/navigation are unavailable while core remains healthy.
4. Preserve logs and investigate on a feature branch.
5. Re-enable only after tests and the live smoke test pass.
