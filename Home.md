Welcome to the project-reactor wiki!

Mono
A Mono represents a single value or no value (0 or 1 element).

Creation Methods
Mono.just(T data): Create a Mono emitting a single value.
Mono.empty(): Create a Mono that completes without emitting any value.
Mono.error(Throwable error): Create a Mono that terminates with an error.
Mono.fromCallable(Callable<T> callable): Create a Mono from a callable.
Mono.fromFuture(Future<T> future): Create a Mono from a Future.
Mono.create(MonoSink<T> sink): Programmatically create a Mono.
Transformation Methods
map(Function<T, R> mapper): Transform the emitted value.
flatMap(Function<T, Mono<R>> mapper): Transform value into another Mono.
filter(Predicate<T> predicate): Emit only if the predicate is true.
doOnNext(Consumer<T> action): Perform an action on the emitted value.
Combining Monos
Mono.zip(Mono<T1>, Mono<T2>, BiFunction<T1, T2, R>): Combine two Monos.
Mono.firstWithSignal(Mono<T>...): Emit from the first Mono that signals.
Error Handling
onErrorResume(Function<Throwable, Mono<T>> fallback): Switch to another Mono on error.
onErrorReturn(T value): Fallback to a default value on error.
doOnError(Consumer<Throwable> action): Perform an action on error.
Execution
block(): Block and return the value (avoid in non-blocking code).
subscribe(Consumer<T> onNext, Consumer<Throwable> onError, Runnable onComplete): Consume values.
Flux
A Flux represents a sequence of values (0 to N elements).

Creation Methods
Flux.just(T... data): Create a Flux emitting specified values.
Flux.fromIterable(Iterable<T> iterable): Create a Flux from an Iterable.
Flux.range(int start, int count): Emit a range of integers.
Flux.interval(Duration period): Emit values at regular intervals.
Flux.create(FluxSink<T> sink): Programmatically create a Flux.
Transformation Methods
map(Function<T, R> mapper): Transform each emitted value.
flatMap(Function<T, Publisher<R>> mapper): Map each value to a Publisher and flatten.
filter(Predicate<T> predicate): Emit only values matching the predicate.
distinct(): Emit distinct elements only.
buffer(int size): Collect values into a buffer of specified size.
Combining Fluxes
Flux.concat(Publisher<T>...): Concatenate multiple Publishers sequentially.
Flux.merge(Publisher<T>...): Merge multiple Publishers concurrently.
Flux.zip(Flux<T1>, Flux<T2>, BiFunction<T1, T2, R>): Combine elements pairwise.
Error Handling
onErrorResume(Function<Throwable, Publisher<T>> fallback): Switch to another Publisher on error.
onErrorContinue(BiConsumer<Throwable, T>): Handle errors and continue processing.
retry(long numRetries): Retry on error a specific number of times.
Execution
subscribe(Consumer<T> onNext, Consumer<Throwable> onError, Runnable onComplete): Consume values.
toStream(): Convert Flux to a blocking Stream.
Common Utilities
doOnNext(Consumer<T> action): Perform an action on each emitted value.
doOnError(Consumer<Throwable> action): Perform an action on error.
doOnComplete(Runnable action): Perform an action on completion.
log(): Log events.