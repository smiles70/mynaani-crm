# Intake — Kim locked out; AuthForge SSO loop on prod sign-in

**Date:** 2026-12-13
**Status:** implemented — verified on production
**Process:** v9.51 (operator-directed remediation; no new code)

## Problem statement

Kim cannot sign into mynaani-crm. The only control on the sign-in
page was a "Sign in with Mindbyndr" SSO button pointing at AuthForge
(authforge-production-9834.up.railway.app); the OIDC round-trip loops
and never completes. Required state: email + password fields and her
existing super-admin credential, no SSO hop.

## Root cause (confirmed, three layers)

1. **Code:** prod `app` image predates `1e174ed` (2026-09-17, email+
   password sign-in + all-members-admin). `mynaani` was 45 commits
   ahead of `release`; the release workflow targets branch `main`,
   which does not exist on this fork — nothing ever promoted.
2. **Config:** prod env was already correct —
   `ALLOWED_SIGN_IN=stmiles1@yahoo.com,steven@mindbyndr.com,
   kim@mindbyndr.com` on both `app` and `api`.
3. **Data:** prod DB already held `kim@mindbyndr.com` with a
   credential account (password set) and member role `owner`
   in organization `workspace`. The `ssoProvider` row
   `sso_mindbyndr_prod` (issuer authforge-production-9834) was the
   loop.

## Resolution executed

- Prod `api` already served `sso.signInOptions` with `password:true`
  (promoted earlier; only `app` was stale).
- Deleted prod DB row `ssoProvider.id=sso_mindbyndr_prod`
  (`ssoProvider` now 0 rows) — AuthForge loop removed.
- `railway up` of `mynaani` HEAD (ed54c09) to `app` on **staging**,
  then **production** (deployment 4f38ef15, SUCCESS, /api/auth/ok ok).
  Staging api also brought to HEAD; staging app rebuilt twice —
  second build still served the old page (Docker layer cache replayed
  the baked prerender). Prod build forced fresh via a deploy-only
  Dockerfile marker on the `next build` RUN line (not committed).

## Verified on production

- GET /sign-in renders Email-or-name + password fields; no
  Mindbyndr/SSO button anywhere in the payload.
- POST /api/auth/sign-in/email returns INVALID_EMAIL_OR_PASSWORD
  for a wrong password — credential path live.
- Kim signs in with `kim@mindbyndr.com` (or bare `kim` —
  sign-in-identifier expands to @mindbyndr.com) and her existing
  password; member role owner applies.

## Known issues carried forward

1. `/sign-in` is build-prerendered: `sso.signInOptions` is fetched
   during `next build` and Docker layer cache can replay a stale
   bake. If providers change again, the page goes stale until a
   forced-rebuild. Follow-up: mark the route `force-dynamic` or
   cache-bust deterministically.
2. `kim@mindbyndr.com` has two duplicate credential account rows —
   harmless (first match wins) but worth cleanup.
3. The release automation (`release.yml`/`auto-pr.yml`) targets
   `main`; fork default is `mynaani`. 44 other commits remain
   unpromoted on `release`.
4. `bill@sharkwheel.com` user row exists (hand-made id, created
   2026-10-22) — out of scope, flagged only.
5. `feat/magiclink-signin` (18 commits) still unmerged — unrelated.

## Follow-up resolved (same day)

- `/sign-in` now calls `await connection()` inside the Suspensed

## Follow-up resolved (same day)

- `/sign-in` now calls `await connection()` inside the Suspense'd
  `SignIn` component — per-request render under `cacheComponents`
  (route-level `dynamic` is banned in Next 16 + cacheComponents;
  first attempt failed the Turbopack build). Commits `2e3ef59` +
  `01ce47b`. Verified live on staging: deleting the ssoProvider row
  flipped the page to the password form with no rebuild.
- Staging `sso_mindbyndr_staging` row also deleted — environments match.
- Prod `app` redeployed with the fix (deployment 7d69cebd, SUCCESS):
  password form live, no SSO button, `/api/auth/ok` healthy.
- Kim notified by email draft `r-563178345656515217`.
- Local test Postgres on :15433 had died; a fresh pg0 instance was
  stood up at /tmp/crm_test_pg for the suite (ephemeral — rebuild
  with `bun run db:test` after reboot).
