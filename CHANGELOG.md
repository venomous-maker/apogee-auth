# Changelog

Every release of apogee-auth, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.1 (2026-12-29)

### Security

- **Signing in no longer tells which accounts exist.** An unknown email was refused without
  checking a password, so the answer came back at once, and the time of a refusal told an
  attacker whether the address had an account. Now an unknown email costs one password check
  too (`Passwords.checkNobody`), in the session guard's `attempt` and `validate` and in the
  Basic guard. A provider with its own `validateCredentials` gets the same check at
  `Passwords`' cost.

## 0.3.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

## 0.2.5 (2026-12-15)

- Dependencies moved to their new releases: apogee-session 0.2.5.

## 0.2.4 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1, apogee-session 0.2.4, apogee-routing 0.3.1.

## 0.2.3 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-session, grav-redis.

## 0.2.2 (2026-11-25)

### Dependencies

- Uses apogee-http 0.3.0, apogee-session 0.2.2, apogee-routing 0.3.0 (from their GitHub tags).

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 releases of apogee-session and grav-redis.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Authentication and authorization for [Apogee](https://github.com/venomous-maker): password hashing, guards that find a request's user (session with remember-me, bearer token, HTTP Basic), the `auth`/`guest`/`can` middleware, and a gate with abilities and policies.
