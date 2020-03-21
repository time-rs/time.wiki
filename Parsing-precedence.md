When parsing a given type, a certain amount of information must be present. If there is more information than necessary, it may be possible to construct two different instances. For example, if we parse the 12-hour clock hour as 5 PM and the minute as 52, but there is also a 24-hour clock hour of 15 present, what should the resulting `Time` be, given the inconsistency? The answer is the 24-hour time takes precedence, but that may not be obvious. This page documents the current necessary information and precedence in the face of conflicting information.

Generally speaking, types are constructed following the given rules, in order:
- Number of assumptions (fewer is preferred)
- Amount of information provided (less is preferred)
- Commonness of usage (more common is preferred)

These rules are by no means absolute. Reordering the precedence will only be done in major releases, since it could break existing code. Adding new options may be done in minor releases, given that the new options is at a lower precedence than any pre-existing.

Follows is the current order of parsing precedence, with the first row being the first checked. If nothing is matched, an `InsufficientInformation` parse error is returned.

## `Time`

| Specifiers                        | Specifier descriptions                                | Notes                                       |
| --------------------------------- | ----------------------------------------------------- | ------------------------------------------- |
| `%H`, `%M`, `%S`, `%N`            | 24-hour clock hour, minute, second, nanosecond        |                                             |
| `%I`, `%p`/`%P`, `%M`, `%S`, `%N` | 12-hour clock hour, AM/PM, minute, second, nanosecond |                                             |
| `%H`, `%M`, `%S`                  | 24-hour clock hour, minute, second                    | Nanoseconds is assumed to be zero           |
| `%I`, `%p`/`%P`, `%M`, `%S`       | 12-hour clock hour, AM/PM, minute, second             | Nanoseconds is assumed to be zero           |
| `%H`, `%M`                        | 24-hour clock hour, minute                            | Seconds is assumed to be zero.              |
| `%I`, `%p`/`%P`, `%M`             | 12-hour clock hour, AM/PM, minute                     | Seconds is assumed to be zero.              |
| `%H`                              | 24-hour clock hour                                    | Minutes and seconds are assumed to be zero. |
| `%I`, `%p`/`%P`                   | 12-hour clock hour, AM/PM                             | Minutes and seconds are assumed to be zero. |

## `Date`

| Specifiers                      | Specifier descriptions               |
| ------------------------------- | ------------------------------------ |
| `%Y`, `%m`/`%b`/`%B`, `%d`/`%e` | Year, month, day                     |
| `%Y`, `%j`                      | Year, ordinal day                    |
| `%G`, `%V`, `%a`/`%A`/`%w`/`%u` | (ISO) Week-based year, week, weekday |
| `%G`, `%U`, `%a`/`%A`/`%w`/`%u` | Year, Sunday-based week, weekday     |
| `%G`, `%W`, `%a`/`%A`/`%w`/`%u` | Year, Monday-based week, weekday     |

Note that when parsing the the century and/or the last two digits of the year, this will override the four-digit year. If the other half of the year was not present, it is assumed to be zero.

## `UtcOffset`

| Specifiers | Specifier descriptions                |
| ---------- | ------------------------------------- |
| `%z`       | UTC offset (sign, hours, and minutes) |

## `PrimitiveDateTime`
See `Date` and `Time`. `PrimitiveDateTime` requires both to be valid.

## `OffsetDateTime`
See `UtcOffset`, `Date` and `Time`. `OffsetDateTime` requires all to be valid.