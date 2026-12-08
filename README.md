# wildj-ide-updates

The Eclipse update site (a p2 repository) for **wildj: Generalize Types with Wildcards**, an Eclipse refactoring that infers `? extends` and `? super` wildcards for Java generics. GitHub Pages serves this branch at **https://jgaltidor.github.io/wildj-ide-updates/**: paste that address into Eclipse's **Help > Install New Software...** (Eclipse 2023-12 or later).

`releases/<version>/` holds each release, signed with PGP key `AE030B12521AAD40C4640D3E03B32359A9AC8427`; `compositeContent.xml`, `compositeArtifacts.xml` and `p2.index` list them all. Released folders are never changed.

Based on the OOPSLA 2014 paper *Refactoring Java Generics by Inferring Wildcards, In Practice* (John Altidor and Yannis Smaragdakis, https://doi.org/10.1145/2660193.2660203). Apache License 2.0.
