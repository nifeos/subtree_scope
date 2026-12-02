# Stranger run, 2026-12-02

The first run of this repository's stranger test, on version 0.1.0 at `8005bc0`, before any tag.
This page records what the stranger did and what it found.

## How it was run

- An agent session (model Sonnet) that followed the README and nothing else. It read no source
  file and no other document in the repository, and it looked through no git history.
- Its working directory held a fresh clone of `main` from GitHub. A second fresh clone served the
  falsification and minimum-version steps, so the full proof run was not disturbed.
- The full Kani run ran under a 16 GiB memory cap.
- Limit of this run: the same session had read this crate's task description beforehand, and the
  Rust toolchain, the three bare-metal targets and Kani 0.68.0 were already installed. So the run
  did not test the Kani install path or the target install on a bare machine.

## Result

| Measure | Outcome |
|---|---|
| Build and tests | passed, `cargo test`: 12 unit tests and 3 documentation tests, no warnings |
| Bare-metal builds | passed, `cargo build --lib` for `aarch64-unknown-none-softfloat`, `riscv64imac-unknown-none-elf` and `x86_64-unknown-none` |
| Proofs | passed: `Complete - 6 successfully verified harnesses, 0 failures, 6 total.` in 15 minutes 27 seconds, with a peak of 5.95 gigabytes of memory |
| A falsification patch | `proofs.a_step_is_one_name.patch` applied with `patch -p1`, then `cargo kani --harness proofs::a_step_is_one_name --exact` failed at `assertion failed: !step.is_empty() && step != b"." && step != b".."` with `VERIFICATION:- FAILED` and `Complete - 0 successfully verified harnesses, 1 failures, 1 total.`; the reverse patch left the tree clean |
| Minimum Rust version | Rust 1.88 passes the tests and the three bare-metal builds with the commands in the README |

## Verdict

The test passes. Every command, timing and output line the README names matched what the stranger
saw: the README says about 18 minutes and about 5.6 gigabytes, and this host took a little under
16 minutes and a little under 6 gigabytes, on the same order. The stranger found no false claim,
no omission and no assumption in the README.

## Findings

None against the README. The Kani install path was not exercised (see the limit above), so the
next run should start from a machine without Kani.
