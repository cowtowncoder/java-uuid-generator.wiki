## Java UUID Generator 5.x Release notes

### 5.0.0 (23-Feb-2024)

* [#53](../issues/53): Increase JDK baseline to JDK 8
* [#81](../issues/81): Add `UUIDUtil.extractTimestamp()` for extracting 64-bit timestamp for all timestamp-based versions
* [#85](../issues/85): Fix `LazyRandom` for native code generation tools (f.ex GraalVM)
* [#94](../issues/94): Add alternate version to UUIDv7 generator that uses random values on every call (not just for different timestamp)
