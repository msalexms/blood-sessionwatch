<p align="center"><img src=".github/header.svg" alt="blood-sessionwatch: Know when a command finished or an SSH session should reopen" width="100%"></p>

# blood-sessionwatch

[![CI](https://github.com/msalexms/blood-sessionwatch/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-sessionwatch/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-sessionwatch?color=d3202f)](https://github.com/msalexms/blood-sessionwatch/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-sessionwatch.svg)](https://bloodpkg.org/pkg/msalexms/blood-sessionwatch/)

**Terminal session watching for Blood.**

For terminal programs that want to notify when a long command finished and to reopen a dropped SSH connection. It has no clock, no I/O and no dependencies: you pass the time in and it answers.

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-sessionwatch/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-sessionwatch/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- Reports a long command once, with how long it ran.
- `deadline` says when to ask again, so there is no need to poll blindly.
- Tells a failed `ssh` connection from a user who logged out.
- Does not take an unanswered password prompt for a connection.
- Retry delays for up to three attempts.
- `human` formats a length of time.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "sessionwatch", source: .Git { url: "https://github.com/msalexms/blood-sessionwatch", tag: "v0.1.2" } }
]
```

Then run `blood pkg lock`.

## Quick start

A session prints for a while and goes quiet. A real program passes its own clock, in nanoseconds:

```blood
namespace app

const SECOND: u64 = 1000000000

pub fn main() -> u8 {
    provide { std.sys.Host } {
        let w = sessionwatch.Watch.new(0)
        // A session that prints once a second for twelve seconds, then stops.
        for i in 1..=12 { w.output(i * SECOND) }
        if w.finished(20 * SECOND) is .Some(ran) {
            say("output stopped after ${sessionwatch.human(ran)}\n")
        }
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## Guide

Call `output` each time the session prints, `input` when somebody types, and `finished` regularly: it is
`finished` that closes a stretch of output. When `ssh` ends:

```blood
if sessionwatch.is_drop(code) && w.was_connected(now) {
    // wait sessionwatch.retry_delay(tries), then open it again
}
```

- A long command is output that kept coming for 10 s and then stopped for 2.5 s.
- `ssh` does not say when it has connected. A session counts as connected when somebody typed in
  it and it is at least 30 s old.
- Three attempts, after 2, 5 and 12 s.

## API

| Item | What it does |
| --- | --- |
| `Watch.new(now)`, `output(now)`, `input()` | Tell it what happens in the session |
| `finished(now)` | How long the output ran, once, when a long run has gone quiet |
| `is_busy()`, `deadline()` | Whether output is coming, and when to ask again |
| `was_connected(now)`, `is_drop(code)`, `retry_delay(tries)` | Whether to reopen, and after how long |
| `human(ns)` | `42 s`, `1 min 5 s`, `1 h 2 min` |
| `LONG_RUN`, `QUIET`, `CONNECTED_AFTER`, `MAX_TRIES` | The thresholds above |

## Platforms

Windows and Linux. The code makes no system calls; CI runs the tests on Linux.

## Limits

- A command that prints nothing while it works is not noticed.
- A command that prints and then asks a question looks finished.
- The thresholds are constants.

## Development

```sh
blood test
```

## Related

- [blood-sessions](https://github.com/msalexms/blood-sessions): saved SSH sessions and the `ssh` arguments that open them.
- [blood-termstream](https://github.com/msalexms/blood-termstream): plain text and scrollback from the same session output.

## Licence

MIT, see [LICENSE](LICENSE).
