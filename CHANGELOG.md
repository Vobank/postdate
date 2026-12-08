# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-08

First tagged release. It collects everything built since the project was started on 2026-11-10.

### Added
- Cloudflare Workers project with the worker (API, authentication, senders, cron dispatcher) and the web
  app (schedule, composer, channels, settings).
- Schedule arithmetic and channel definitions: SMTP email, Resend, Telegram, Discord, Slack and generic webhooks.
- Accounts with email and password sign-in, richer schedules (repeats, chosen weekdays, end date or count),
  in-app guides and a new sign-in page.
- Installer and a way to run Postdate on your own computer (`install.cmd`, `install.sh`, `Postdate.cmd`,
  `postdate.sh`), plus a setup script for deploying to your own Cloudflare account.
- Interface translated into twelve more languages (thirteen in total).
- README with screenshots, license, security notes and contributing guide.
- CI that runs the type check, tests and build; an ESLint job (typescript-eslint, toolchain in `lint/`).

### Changed
- Documentation describes the installer, accounts and guides; screenshots refreshed.

[1.0.0]: https://github.com/Vobank/postdate/releases/tag/v1.0.0
