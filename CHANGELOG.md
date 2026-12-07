# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## Unreleased

- First version.
- A refusal answers with a `moho_abi::service_error::Code`, through `Refusal::code`, and the crate
  depends on `moho_abi` for it and for the rights arithmetic.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
