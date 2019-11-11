## Scope

Most things that simplify handling of dates and times are in the scope of the time crate.

Some things are specifically _not_ in scope.

- Nothing should implicitly rely on the system's time zone. Passing a time zone as a parameter or a function returning the time zone is acceptable. This restriction ensures that nothing surprising happens when running the same code on different systems.
- Nothing should implicitly rely on the system's locale. Parsing and formatting methods may be added in the future, but the locale must be passed as an argument, similar to `parse_language` requiring a `Language` today.

This list is by no means exhaustive. Additional items that are not in scope will be added to this list as they are brought up.

Explicitly in scope, but not yet implemented include the following:

- Full timezone support, relying on tzdb.
- `Period` type, which would be useable with a zoned `DateTime`. While this would expose a similar (if not identical) API to `Duration`, the advantage is that it could take into account leap seconds, DST, etc. As such, a `Period` would not be directly convertable to a `Duration` - one minute could be either 59, 60, or 61 seconds.

## Strategy

Wherever possible, types are implemented as wrappers around those in the standard library. Additional functionality is still able to be provided, such as allowing a `Duration` to be negative.

Some types (like `Sign`) were helpful to implement generically, simplifying arithmetic implementations. They _may_ be extracted to a separate crate in the future and re-exported in time.

## Future plans

If all necessary reviews go well, my intent is to release time v0.2 shortly after the release of rust 1.40. This will allow the use of the `#[non_exhaustive]` attribute in a few places, guaranteeing that users don't use the hidden-in-documentation `__nonexhaustive` variants/fields.

For post-v0.2 features, eventually I'd like to support tzdb, including automatic time zone shifts for DST and native leap second support. I'd also like to be able to have `5.seconds()` be able to return either a `time::Duration` _or_ `std::time::Duration`, but the compiler is currently unable to infer the return type and choose the appropriate trait to use.
