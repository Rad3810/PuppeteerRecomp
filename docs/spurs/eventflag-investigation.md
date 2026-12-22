# SPURS EventFlag Initialization — NULL Taskset Investigation

## Findings

The game initializes SPURS at:

- SPURS address: `0x00812700`

`_cellSpursEventFlagInitialize` is called multiple times during initialization.

For the EventFlag that ultimately gets stuck, the arguments are:

| Argument | Value |
|---|---|
| `spurs` | `0x00812700` |
| `taskset` | `0x00000000` (NULL) |
| `clearMode` | `0` |
| `direction` | `1` |

## Suspected implementation issue

The current implementation of `_cellSpursEventFlagInitialize` in PS3Recomp ignores the `spurs` argument and only passes `taskset` to `cellSpursEventFlagInitialize`.

Since `taskset` is NULL, the resulting EventFlag state is:

- `EF_IS_IWL = 0`
- `EF_ADDR = 0x0000000000000000`

## Runtime symptoms

Subsequently, the PPU gets stuck waiting for event pattern `0x0001` in AND mode.

The EventFlag bits remain at `0`, and the waiting PPU thread never resumes.

## Current conclusion

The initialization path appears to mishandle the SPURS EventFlag initialization arguments when `taskset` is NULL.

This is a strong candidate for the current EventFlag deadlock.

## Next investigation steps

1. Verify the expected behavior of `_cellSpursEventFlagInitialize` when `taskset == NULL`.
2. Compare the PS3Recomp implementation against the actual PS3 SPURS API behavior.
3. Determine how `spurs` and `taskset` should be handled in this initialization path.
4. Verify whether correcting initialization produces a valid EventFlag address and allows the waiting PPU thread to resume.
5. Trace the SPU-side event signaling to confirm that the expected `0x0001` pattern is eventually delivered.
