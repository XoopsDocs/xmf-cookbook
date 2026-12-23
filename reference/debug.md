# Debug

The `Xmf\Debug` class contains methods to assist in debugging.

## Debug::dump\(...$args\)

Dump one or more variables. Multiple arguments can be specified, and each will be dumped.

## Debug::backtrace\(\)

Display debug backtrace.

## Debug::startTrace\(_$tracefile_, _$collect\_params_, _$collect\_return_\)

Start an Xdebug function trace, if Xdebug is available. The trace is written to _$tracefile_.

## Debug::stopTrace\(\)

Stop the trace started with startTrace\(\).

