# Flux

A Flux represents a sequence of values (0 to N elements).

## Creation Methods

* Flux.just(T... data): Create a Flux emitting specified values.

* Flux.fromIterable(Iterable<T> iterable): Create a Flux from an Iterable.

* Flux.range(int start, int count): Emit a range of integers.

* Flux.interval(Duration period): Emit values at regular intervals.

* Flux.create(FluxSink<T> sink): Programmatically create a Flux.

## Transformation Methods

* map(Function<T, R> mapper): Transform each emitted value.

* flatMap(Function<T, Publisher<R>> mapper): Map each value to a Publisher and flatten.

* filter(Predicate<T> predicate): Emit only values matching the predicate.

* distinct(): Emit distinct elements only.

* buffer(int size): Collect values into a buffer of specified size.

## Combining Fluxes

* Flux.concat(Publisher<T>...): Concatenate multiple Publishers sequentially.

* Flux.merge(Publisher<T>...): Merge multiple Publishers concurrently.

* Flux.zip(Flux<T1>, Flux<T2>, BiFunction<T1, T2, R>): Combine elements pairwise.

## Error Handling

* onErrorResume(Function<Throwable, Publisher<T>> fallback): Switch to another Publisher on error.

* onErrorContinue(BiConsumer<Throwable, T>): Handle errors and continue processing.

* retry(long numRetries): Retry on error a specific number of times.

## Execution

* subscribe(Consumer<T> onNext, Consumer<Throwable> onError, Runnable onComplete): Consume values.

* toStream(): Convert Flux to a blocking Stream.

## Common Utilities

* doOnNext(Consumer<T> action): Perform an action on each emitted value.

* doOnError(Consumer<Throwable> action): Perform an action on error.

* doOnComplete(Runnable action): Perform an action on completion.

* log(): Log events.