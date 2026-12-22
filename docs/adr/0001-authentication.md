# 0001: Local Authentication Pilot

- Status: Proposed
- Scope: Isolated local NestJS authentication pilot

## Context

The pilot needs a small authentication mechanism to support local development
and testing. It will accept email/password credentials and issue a JWT bearer
access token.

No email verification is required for this isolated pilot.

## Decision

The pilot will provide:

- `POST /auth/register` using email and password.
- `POST /auth/login` using email and password.
- JWT bearer access tokens.
- No email verification step.
- `409 Conflict` for duplicate registration.

The duplicate-registration response may reveal whether an email is already
registered, creating an account-enumeration risk.

## Considered Options

- Email/password authentication: selected for the pilot.
- Social or federated authentication: not selected.
- Session or cookie authentication: not selected for this pilot.

## Consequences

- The pilot is simple to exercise locally.
- Duplicate registration is distinguishable to callers.
- Password policy and hashing details remain unspecified.
- JWT expiry and signing/key handling remain unspecified.
- Rate limiting remains unspecified.
- Database choice remains unspecified.
- Account-enumeration risk must be assessed by an architect before broader use.

The following items require an architect decision:

- Password policy
- Password hashing parameters
- JWT expiry
- JWT signing and key handling
- Rate limits
- Database choice
- Account-enumeration mitigation
