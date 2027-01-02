# context/ — durable knowledge about this repository

Everything that explains *why* the code looks like it does and that a newcomer cannot re-derive from reading it.

| File | Contents |
| --- | --- |
| `architecture.md` | module layout, data flow, the layer this repo implements |
| `hardware-protocol.md` | telegrams, command/response pairs, timing, error codes (device repos) |
| `device-notes.md` | quirks observed on the bench, with date and firmware/serial where known |

Guidelines:

- Write facts you verified, with the command or observation that proved them.
- Keep secrets out: ports, serials and host names are configuration, not context.
- Date entries — hardware behaviour changes with firmware.
