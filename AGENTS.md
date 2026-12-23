# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Keep every line of the settings overrides block and the `check_password` guard in `ensure-superuser`.** Each looks removable and is not: without `SECURE_PROXY_SSL_HEADER` logins fail with a CSRF 403 that reads as a wrong password, without the `SECRET_KEY` override or with an unconditional `set_password` every login session ends, and without `os.makedirs` for `data/` every `manage.py` command dies configuring logging.
- **Don't set `USE_X_FORWARDED_HOST`, and don't build `ALLOWED_HOSTS` or `CSRF_TRUSTED_ORIGINS` from the interface's addresses.** StartOS does not strip a client's `X-Forwarded-Host`, and a `.const()` read of the addresses restarts the service whenever a gateway gains or loses one.
- **Keep the daemon's shell wrapper and `runAsInit` together.** The controller has no SIGTERM handler, so alone as PID 1 it ignores the stop signal until the timeout; without `runAsInit` its children outlive it and a restart starts a second set beside them.
