## Java UUID Generator 5.x Release notes

### 5.3.0 (not yet released)

* [#156](../pull/156): Reject unpaired surrogates in `NameBasedGenerator.generate(String)`

### 5.2.1 (23-Dec-2026)

* [#149](../issues/149): EthernetAddress(long) retains bits outside the documented address range
* [#153](../pull/153): Seed clock sequence and Jug dummy node id from `SecureRandom`
* [#154](../pull/154): Fix reused random bytes in `RandomBasedGenerator.generate()`
* [#155](../pull/155): Reject trailing groups in EthernetAddress string parsing

### 5.2.0 (05-Dec-2025)

* [#124](../issues/124): `TimeBasedEpochGenerator` should prevent overflow
* [#139](../issues/139): Upgrade tests from JUnit 4 to JUnit 5

### 5.1.0 (02-Jun-2024)

* [#99](../issues/99): New factory method to create TimeBasedEpochRandomGenerator
* [#105](../issues/105): `UUIDUtil.extractTimestamp()` is broken for versions 1 and 6

### 5.0.0 (23-Feb-2024)

* [#53](../issues/53): Increase JDK baseline to JDK 8
* [#81](../issues/81): Add `UUIDUtil.extractTimestamp()` for extracting 64-bit timestamp for all timestamp-based versions
* [#85](../issues/85): Fix `LazyRandom` for native code generation tools (f.ex GraalVM)
* [#94](../issues/94): Add alternate version to UUIDv7 generator that uses random values on every call (not just for different timestamp)
