Async depends on [`phpgt/promise`](https://www.php.gt/promise/), so the loop can track `Deferred` objects while their work is being processed in small steps.

This is useful when a task should not block the whole script. Instead of reading a file, stream, or queue item all at once, we can process a small piece on each tick and resolve the promise when the task is complete.

## The preferred approach: track completion only

If another part of your code already decides when work should be processed, use `trackDeferred()`:

```php
use GT\Async\Loop;
use GT\Promise\Deferred;

$loop = new Loop();
$deferred = new Deferred();

$loop->trackDeferred($deferred);
$loop->haltWhenAllDeferredComplete(true);
```

This tells the loop:

- this deferred task is part of the loop lifecycle
- remove it from tracking when it completes
- halt the loop when all tracked deferred tasks have completed

`trackDeferred()` does **not** attach any process callbacks to a timer.

## Attaching deferred processing to a timer

If we do want the loop to attach a deferred task's process callbacks to a timer, `addDeferredToTimer()` is available:

```php
use GT\Async\Timer\PeriodicTimer;
use GT\Promise\Deferred;

$timer = new PeriodicTimer(0.1, true);
$deferred = new Deferred();

$deferred->addProcess(function() {
	// Process one small step here.
});

$loop->addTimer($timer);
$loop->addDeferredToTimer($deferred, $timer);
```

> [!WARNING]
> `addDeferredToTimer()` is deprecated. Prefer `trackDeferred()` unless you specifically need the loop to wire the process callbacks onto a timer for you.

## Halting when all deferred work is complete

The loop can halt itself when the tracked deferred list becomes empty:

```php
$loop->haltWhenAllDeferredComplete(true);
$loop->addHaltCallback(function() {
	echo "All deferred work is complete.", PHP_EOL;
});
```

This is useful when the loop should stay alive only for as long as there is outstanding asynchronous work.

## A small example

```php
use GT\Async\Loop;
use GT\Async\Timer\PeriodicTimer;
use GT\Promise\Deferred;

$loop = new Loop();
$timer = new PeriodicTimer(0.1, true);
$stepsRemaining = 5;
$deferred = new Deferred();

$deferred->addProcess(function() use(&$stepsRemaining, $deferred) {
	echo ".";
	$stepsRemaining--;

	if($stepsRemaining === 0) {
		$deferred->resolve("Complete");
	}
});

$deferred->getPromise()->then(function(string $message) {
	echo PHP_EOL, $message, PHP_EOL;
});

$loop->addTimer($timer);
$loop->addDeferredToTimer($deferred, $timer);
$loop->haltWhenAllDeferredComplete(true);
$loop->run();
```

Each timer tick advances the task by one step. When the deferred resolves, the loop removes it from tracking and halts because there is no more deferred work left.

---

Next, continue with [[Events]] for the package's publish-subscribe classes.
