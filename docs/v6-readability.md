# V6 readability release

- V5 workplace metrics remain self-reported. No invented outcomes; partner discovery is a baseline only.
- Bilingual summaries for all eight project cards; existing manifest details and demos preserved.
- Existing palette, Paperlogy font files, theme tokens and screenshots unchanged.
- Korean editorial review: profile, portfolio-facing labels and summaries; demo operation strings and full technical specifications preserved for regression safety.
- Private denylist remains outside the public repository. Configure the repository Actions secret `PORTFOLIO_DENYLIST` with the reviewed UTF-8 list. The workflow writes it only to a temporary runner file and removes it after testing. If missing, public regression tests run, but deployment is blocked. Full private-list-dependent checks remain mandatory for release.

- Browser test discovery now runs before Chromium installation; profile JSON is read using Node filesystem APIs instead of a native JSON import. Public browser tests and the mandatory private security release gate have separate results. When the private list is available, unit tests are rerun with the list and the remaining browser security tests are executed; a missing list blocks deployment explicitly.
