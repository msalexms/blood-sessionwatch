# blood-sessionwatch

Watching terminal sessions for [Blood](https://github.com/anomalyco/blood): tell when a long
command finished, and when a dropped SSH connection is worth reopening.

```
Dep { name: "sessionwatch", source: .Git { url: "https://github.com/OWNER/blood-sessionwatch", tag: "v0.1.0" } }
```

```
let w = sessionwatch.Watch.new(now)
w.output(now)                       // each time the session prints
if w.finished(now) is .Some(ran) {  // each tick
    notify("output stopped after ${sessionwatch.human(ran)}")
}
// when ssh ends:
if sessionwatch.is_drop(code) && w.was_connected(now) {
    // wait sessionwatch.retry_delay(tries), then open it again
}
```

- A long command is output that kept coming for 10 s and then stopped for 2.5 s. A command that
  prints nothing while it works is not noticed.
- `ssh` does not say when it has connected. A session counts as connected when somebody typed in
  it and it lived 30 s, so an unanswered password prompt is not retried forever.
- Three attempts, after 2, 5 and 12 s.
- Times are nanoseconds you pass in: no clock, no IO, no dependencies.

`blood test` runs the tests. MIT license.
