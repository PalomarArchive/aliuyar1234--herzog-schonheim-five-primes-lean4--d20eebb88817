# Herzog–Schönheim for five primes

[Ali Uyar](https://orcid.org/0009-0005-7490-8446) · [Paper and Lean sources, v2](https://doi.org/10.5281/zenodo.25139322) · [Verification record](https://github.com/aliuyar1234/verified-math-bounds/blob/main/192-herzog-schonheim-conjecture/LEAN_STATUS.md)

Let a group G be partitioned into left cosets gᵢHᵢ of subgroups Hᵢ. The indexing set is finite with at least two elements. Every element of G belongs to exactly one part. The subgroups may repeat.

* **Theorem 94** (`HerzogSchonheim.Results.theorem94`). If G is finite and at most five distinct primes divide its order, then [G : Hᵢ] = [G : Hⱼ] for some i ≠ j. Equivalently, two parts have equal size. Prime exponents are unrestricted and G need not be solvable.
* **Corollary 94.1** (`HerzogSchonheim.Results.corollary941`). Let G be any group, possibly infinite. Suppose the indices [G : Hᵢ] are pairwise distinct. Let N be the intersection over i of the normal cores of Hᵢ, where each core is the intersection of all G-conjugates of that subgroup. Then G/N is finite and at least six distinct primes divide its order.

The general [Erdős problem 274](https://www.erdosproblems.com/274) remains open. The result covers infinitely many group orders and includes nonsolvable groups. [Menon](https://arxiv.org/abs/2611.11002) treats solvable groups and motivates the localization method. This proof imports no code from [that formalization](https://palomar-registry.org/entry?id=PALOMAR-2026-10-02-000004&version=1). Priority has not been established here.

## Proof and scope

The common-core quotient preserves each index. A four-prime theorem, restrictions on the prime divisors and a large-prime estimate reduce the argument to orders supported on {2,3,5,7,p} with p in {11,13,17,19,23}. The [last reduction](HerzogSchonheim/FinalReduction.lean) combines [inner density](HerzogSchonheim/InnerResult.lean), [packing over fibers](HerzogSchonheim/MiddleGlobal.lean) and [intersection estimates in the alternating group on seven letters](HerzogSchonheim/SevenFinish.lean). Lean checks the finite tables. The argument avoids the classification of finite simple groups.

The two statements agree with the paper. Some intermediate estimates differ. The comparison covers these two conclusions, with no external computational assumptions. Only the standard axioms `propext`, `Classical.choice` and `Quot.sound` are permitted.

## Reproduce

With Elan installed, run the following at the repository root.

```sh
lake exe cache get
lake build
lake env leanchecker -v Challenge HerzogSchonheim Solution
```

Lean and Mathlib are pinned to 4.35.0. [Challenge.lean](Challenge.lean) imports only Mathlib modules. Its two statement placeholders let Comparator check the types independently. [Solution.lean](Solution.lean) uses [the original statement definitions](HerzogSchonheim/Statements.lean) through the proof library and never imports the Challenge. The solution contains no placeholders. The full audit script is in the paper archive. [comparator.json](comparator.json) selects both results and [formalization.yaml](formalization.yaml) records the sources and scope.

AI coding agents operated by Ali Uyar assisted with research, formalization, verification and writing. Independent human peer review is pending. Repository code is released under the [MIT license](LICENSE).
