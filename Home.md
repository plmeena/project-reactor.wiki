Welcome to the project-reactor wiki!

# Mono

A Mono represents a single value or no value (0 or 1 element).

## Creation Methods

* Mono.just(T data): Create a Mono emitting a single value.

* Mono.empty(): Create a Mono that completes without emitting any value.

* Mono.error(Throwable error): Create a Mono that terminates with an error.

* Mono.fromCallable(Callable<T> callable): Create a Mono from a callable.

* Mono.fromFuture(Future<T> future): Create a Mono from a Future.

* Mono.create(MonoSink<T> sink): Programmatically create a Mono.

## Transformation Methods

* map(Function<T, R> mapper): Transform the emitted value.

* flatMap(Function<T, Mono<R>> mapper): Transform value into another Mono.

* filter(Predicate<T> predicate): Emit only if the predicate is true.

* doOnNext(Consumer<T> action): Perform an action on the emitted value.

## Combining Monos

* Mono.zip(Mono<T1>, Mono<T2>, BiFunction<T1, T2, R>): Combine two Monos.

* Mono.firstWithSignal(Mono<T>...): Emit from the first Mono that signals.

## Error Handling

* onErrorResume(Function<Throwable, Mono<T>> fallback): Switch to another Mono on error.

* onErrorReturn(T value): Fallback to a default value on error.

* doOnError(Consumer<Throwable> action): Perform an action on error.

## Execution

* block(): Block and return the value (avoid in non-blocking code).

* subscribe(Consumer<T> onNext, Consumer<Throwable> onError, Runnable onComplete): Consume values.

