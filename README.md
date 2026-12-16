Adaptive Storage Framework — Waylith Compatibility Edition

An unofficial fork of Adaptive Storage Framework for RimWorld 1.7 running on Waylith (Android).

Changes

- Replaced direct access to private "List<T>" fields with public collection operations.
- Reworked "UnwrapReadOnlyArray" and affected internal callers.
- Adjusted collection handling in storage rendering, pooled lists and stat calculations.
- Fixed invisible storage buildings and items on Waylith.
- Preserved original storage behavior and capacity.

Status

Tested and working on Waylith Android. Further rendering optimizations are planned.

Installation

Use this fork as a replacement for the original ASF. Do not load both simultaneously.

Credits

All credits to bradson, Soul, Phaneron and the original contributors.

Distributed under the original MIT license.