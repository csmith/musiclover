# Changelog

## 1.1.3 - 2026-12-11

- Update to Go 1.27.5 (GO-2026-7051, CVE-2026-97044)
- Dependency updates

## 1.1.2 - 2026-11-12

- Update golang.org/x/image to v0.45.0 (GO-2026-6222)
- Update to Go 1.27.4

## 1.1.1 - 2026-10-20

- Build with Go 1.27.3 and use dockerbase 1.20261020.1, both of which stop
  trusting the compromised eMudhra intermediate CA.

## 1.1.0 - 2026-08-24

- Handle ListenBrainz rate limiting more gracefully: requests are paced based
  on the API's rate limit headers, and rate limited requests are retried with
  increasing backoff instead of giving up after three attempts.
- When running periodically, a failed sync no longer exits the process: it is
  logged and retried at the next update, rather than being restarted straight
  back into the same rate limit. A failure syncing to one destination no
  longer stops the others being attempted.
- Send a `User-Agent` identifying musiclover to ListenBrainz, reuse HTTP
  connections, and log the running version at startup. Docker images now
  report the git commit they were built from.

## 1.0.0 - 2025-10-04

_Initial release._