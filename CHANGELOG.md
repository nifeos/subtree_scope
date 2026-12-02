# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- Error numbers are FreeBSD's (`sys/sys/errno.h`), not Linux's: `Refusal::Symlink` answers `ELOOP`
  as 62.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
