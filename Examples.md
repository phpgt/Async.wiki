This repository includes three small example scripts in the `example/` directory.

## Delays

`01-delay-1-5-10-seconds.php` uses one `IndividualTimer` with three trigger times.

It shows:

- adding absolute trigger times with `addTriggerTime()`
- attaching one callback that runs on every trigger
- running the loop until no scheduled work remains

## Countdown

`02-countdown.php` combines:

- an `IndividualTimer` that halts the loop after five seconds
- a `PeriodicTimer` that prints a countdown once per second
- another `PeriodicTimer` that prints dots more frequently

This is a good example of several timers sharing one loop.

## Promise-based work

`03-promise.php` wraps a slow file reader in a class that returns a promise.

It shows:

- adding deferred process callbacks
- attaching that deferred work to a timer
- resolving promises when the work is complete
- halting the loop automatically when all deferred work is done

The example uses `addDeferredToTimer()`, which still works, but remember that the method is deprecated in favour of `trackDeferred()` when callback attachment is not needed.
