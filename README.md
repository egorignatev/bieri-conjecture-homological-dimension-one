# Bieri's Conjecture on Groups of Homological Dimension One

**Author:** Egor Ignatev  
**Manuscript date:** 17 December 2026  
**First public version:** 18 December 2026 (v1.0)  
**Status:** Research preprint presenting a proposed proof; not peer-reviewed.  
**MSC 2020:** Primary 20J05; secondary 20E05, 20C07, 20F05.

[**Read the proposed proof of Bieri’s conjecture (PDF)**](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/bieri-conjecture.pdf) · [Version 1.0 release](https://github.com/egorignatev/bieri-conjecture-homological-dimension-one/releases/tag/v1.0) · [Paper landing page](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/) · [По-русски](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/ru/) · [Citation metadata](CITATION.cff) · [SHA-256 checksum](SHA256SUMS)

## Abstract

We propose a proof of Bieri’s conjecture that every group of integral homological dimension one is locally free. The main step is a finite approximation theorem. If F is free of finite rank, N is normal in F and F/N is torsion-free, then F/[N,N] is locally embeddable into finite groups. We construct the approximations by lifting commuting permutations associated to edges of the Cayley graph of F/N. Flatness of the augmentation ideal then gives approximations by torsion-free virtually abelian groups. A triangular matrix argument proves projectivity.

## Main statements in the manuscript

**Theorem 1.1: Bieri's conjecture (proposed proof).** Every group G of integral homological dimension at most one is locally free. In particular, if G is finitely generated, then G is free.

In notation: if `hd_Z(G) ≤ 1`, then every finitely generated subgroup of G is free.

**Theorem 1.2: Approximation theorem (claimed).** Let F be a finitely generated free group and N a normal subgroup of F. If F/N is torsion-free, then F/[N,N] is locally embeddable into finite groups (LEF).

These are the statements claimed in the manuscript, not a report of independent verification or acceptance by the mathematical community. The full argument appears in the PDF, with the reduction in Section 2 and the approximation proof in Sections 3–5.

## Relation to the open problem

The paper addresses Bieri's question on groups of homological dimension one: whether every finitely generated group of integral homological dimension one is free. The introduction explains how this question is related to the Stallings–Swan theorem, the Atiyah conjecture, and prior results on locally indicable and residually nilpotent groups.

## Status of Bieri's conjecture: December 2026 preprint

On 18 December 2026, Egor Ignatev publicly released a preprint proposing a proof of Robert Bieri's conjecture on groups of homological dimension one. This is a claimed solution, not an independently verified or peer-reviewed result. The full argument and bibliographic record are available from the [academic landing page](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/) and the [original v1.0 release](https://github.com/egorignatev/bieri-conjecture-homological-dimension-one/releases/tag/v1.0).

For background and equivalent formulations, see Ioannis Emmanouil, [*Groups of Homological Dimension One*](https://doi.org/10.1017/9781316771327.003) (2017).

## Гипотеза Бьери о группах гомологической размерности один

18 декабря 2026 года Егор Игнатьев опубликовал препринт с предполагаемым доказательством гипотезы Бьери о локальной свободности групп целочисленной гомологической размерности один. Для конечно порождённых групп вопрос состоит в том, свободна ли каждая такая группа гомологической размерности один над ℤ. Независимая проверка доказательства ещё не завершена.

[Формулировка и схема доказательства на русском языке](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/ru/) · [Препринт на английском языке (PDF)](https://egorignatev.github.io/bieri-conjecture-homological-dimension-one/bieri-conjecture.pdf)

## How to cite

Ignatev, Egor. *Bieri's Conjecture on Groups of Homological Dimension One*. Research preprint, 2026. Manuscript dated 17 December 2026. Public version 1.0: https://github.com/egorignatev/bieri-conjecture-homological-dimension-one/releases/tag/v1.0.

```bibtex
@unpublished{Ignatev2026Bieri,
  author = {Ignatev, Egor},
  title = {{Bieri's Conjecture on Groups of Homological Dimension One}},
  year = {2026},
  url = {https://github.com/egorignatev/bieri-conjecture-homological-dimension-one/releases/tag/v1.0},
  note = {Research preprint; manuscript dated 17 December 2026}
}
```

## Verification and version history

The PDF in this repository is an unmodified copy of the supplied manuscript. Its SHA-256 digest is:

```text
46d9b7f6596e283b603e9f1e36085ec572a746c02e24a2d61fe7f74219109269
```

Compare this digest with the downloaded PDF to verify that its bytes match this version. Any substantive revision should be released as a new version, not silently replace the first public version.

## AI use

The manuscript states: “OpenAI’s ChatGPT was used in developing the argument and writing the manuscript.”

## Keywords

Bieri's conjecture; homological dimension one; locally free groups; augmentation ideal; Fox derivatives; local embeddability into finite groups (LEF); group homology; Stallings–Swan theorem.
