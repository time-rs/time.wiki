The time crate is guaranteed to work on the three most recent stable releases (including the current). This ensures that if you are using a compiler from the past few months, it will compile.

Bumping the minimum supported Rust version is not considered a breaking change, and will only bump the minor version. However, an effort will be made to avoid bumping the minimum version when feasible.

The minimum supported Rust version is indicated in both documentation and the repository's README.

The initial release of v0.2.0 has a minimum rustc of 1.40.0. This was lowered to 1.34.0 in v0.2.3.