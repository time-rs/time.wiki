The time crate is guaranteed to work on the six most recent stable releases (including the current). This ensures that if you are using a compiler from the past 30-36 weeks, it will compile.

As of the time of writing this, the current release is 1.43. As such, the _guaranteed_ MSRV is 1.38. See below for the _actual_ current MSRV.

Bumping the minimum supported Rust version is not considered a breaking change, and will only bump the minor version. However, an effort will be made to avoid bumping the minimum version when feasible.

The minimum supported Rust version is indicated in both documentation and the repository's README.

Minimum supported Rust version history:

| time version | MSRV |
| --- | --- |
| 0.2.0 — 0.2.2 | 1.40.0 |
| 0.2.3 — 0.2.10 | 1.34.0 |
| 0.2.11 — current | 1.32.0 |
