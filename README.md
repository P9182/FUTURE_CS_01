# OWASP Juice Shop – Practice Evidence

## Purpose
This folder contains screenshots from my local OWASP Juice Shop security learning exercise.

## Target
http://localhost:3000

## Environment
- OWASP Juice Shop (local training lab)
- Browser: Google Chrome
- Tool: Chrome Developer Tools

## Scope
Read-only observation of the application and its HTTP response security headers.

## Note
This is a local training exercise, not an assessment of a live public website.
## Preliminary Header Observations

- X-Content-Type-Options: nosniff – Present
- X-Frame-Options: SAMEORIGIN – Present
- Referrer-Policy: strict-origin-when-cross-origin – Present
- Content-Security-Policy: Not observed
- Strict-Transport-Security: Not observed on local HTTP

These are preliminary observations from a local training lab.