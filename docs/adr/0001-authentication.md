# ADR-0001: Local NestJS Authentication Pilot

- Status: Proposed; design choices documented, formal repository approval pending
- Scope: Loopback-only isolated pilot; not for staging or production

## Context

The pilot exercises email/password registration and JWT login in a new NestJS
service. It uses synthetic data and must not be exposed outside the developer's
local machine.

## Decision

- Expose `POST /auth/register` and `POST /auth/login` as public authentication
  operations. Registration returns a user record only; login returns the token.
- Normalize email by trimming surrounding whitespace and lowercasing before
  lookup and uniqueness checks. Reject unknown request fields.
- Require 12–128 characters for new passwords. Do not impose character-class
  rules or trim passwords. Hash with Argon2id using `memoryCost=65536 KiB`,
  `timeCost=3`, and `parallelism=1`; revisit and benchmark before any broader use.
- Return `409` for duplicate registration. This discloses account existence and
  is accepted only for the isolated pilot. Login returns the same generic `401`
  for unknown email and wrong password; perform a dummy Argon2id verification
  for unknown accounts.
- Issue HS256 JWT access tokens with `sub`, `iss`, `aud`, `iat`, and `exp`; set
  `exp` to 15 minutes after issuance. Require `APP_JWT_SIGNING_KEY` (at least
  32 random bytes), `APP_JWT_ISSUER`, and `APP_JWT_AUDIENCE` at startup. Fail
  startup if any are absent or invalid; never use a fallback key or commit key
  values. No refresh token or revocation mechanism is included.
- Store accounts in a single-process in-memory store. Recheck uniqueness at the
  final synchronous insert. Data is lost when the process stops; no migrations
  are used.
- Apply an in-process per-IP limit of 5 requests per minute to each auth
  endpoint using NestJS throttling. Return `429` with `Retry-After`. This is a
  local test limit, not a substitute for gateway protection.
- Return `400` problem details for validation and malformed JSON, reject unknown
  fields, and use the registered codes in `docs/api/error-codes.yaml`.
- Bind the server to `127.0.0.1`. Do not expose it on a network or use real
  credentials, email, or personal data.

## Considered Options

- Password hashing: Argon2id selected; bcrypt and PBKDF2 not selected.
- Token lifetime: fixed 15-minute access token selected; refresh tokens are out
  of scope.
- Storage: in-memory single-process store selected for the isolated pilot;
  persistent databases are out of scope.
- Duplicate registration: explicit `409` selected for this local test despite
  its account-enumeration risk.
- Rate limit: local in-process per-IP throttle selected because this pilot has
  no gateway.

## Consequences

- This design is suitable only for local behavior testing. It is not a
  production security or deployment approval.
- Production use requires new decisions for persistent storage, migration and
  rollback, key management and rotation, gateway rate limiting, email
  verification, monitoring, and deployment.
- The draft remains subject to authorized human review and formal approval in
  `docs/handoff/approvals.md`.
