Welcome to the project-reactor wiki!

# Mono

A Mono represents a single value or no value (0 or 1 element).

## Creation Methods

Mono.just(T data): Create a Mono emitting a single value.

Mono.empty(): Create a Mono that completes without emitting any value.

Mono.error(Throwable error): Create a Mono that terminates with an error.

Mono.fromCallable(Callable<T> callable): Create a Mono from a callable.

Mono.fromFuture(Future<T> future): Create a Mono from a Future.

Mono.create(MonoSink<T> sink): Programmatically create a Mono.
