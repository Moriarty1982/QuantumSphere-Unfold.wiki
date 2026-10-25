# Worked example: symmetry and Koide

[Back to step 4](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Document-guide#4-from-symmetry-to-a-number-koide) · [Deutsche Hauptfassung](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Beispiel-Koide)

This short calculation illustrates how the Companion identifies an additional assumption. Source: [Koide and Local Kernel Construction](https://github.com/Moriarty1982/QuantumSphere-Unfold/blob/64973efe8409cfd2ae985fbbd17b4ebc95845780/sources/research/parts/koide-and-kernel.tex), `v480:koide-equal-norm`. These are teaching examples, not measured particle masses.

## Step 1: Define the quantity

Take three nonnegative numbers x₀, x₁, x₂, not all zero. In a mass interpretation they would be √m₀, √m₁, √m₂. Define:

K = (x₀² + x₁² + x₂²) / (x₀ + x₁ + x₂)².

What additional structure would force K = 2/3?

## Step 2: Split average and deviation

For x = (1,2,3), the average is A = 2. Let u = (2,2,2) and d = (−1,0,1). Then x = u + d. Since the entries of d sum to zero, u and d are orthogonal.

Thus ‖x‖² = ‖u‖² + ‖d‖² = 12 + 2 = 14. The entries sum to 6, giving K = 14/36 = 7/18.

## Step 3: Identify what symmetry preserves

Cyclic permutation gives (2,3,1) or (3,1,2). The sum and sum of squares stay unchanged, so K stays unchanged. This explains preservation, not a particular value. Even the fully symmetric vector (1,1,1) has K = 1/3.

## Step 4: Find the extra condition

In general u = A(1,1,1), so ‖u‖² = 3A² and (Σxᵢ)² = 9A². Therefore:

K = 1/3 + ‖d‖²/(9A²).

K equals 2/3 precisely when ‖d‖² = 3A² = ‖u‖². The average and deviation components must have equal squared norms.

## Step 5: Check and interpret

An exact teaching example is x = (1,1,4 + 3√2). For x = (1,1,t), the condition K = 2/3 becomes t² − 8t − 2 = 0. Its positive root is t = 4 + 3√2.

This constructs a suitable vector. It does not explain why native operators produce the real lepton masses or this norm condition. The calculation identifies the extra duty for a physical model.

**Checkpoint:** Can you explain why “cyclically invariant” and “equal to 2/3” are different claims?

[Continue with step 5](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Document-guide#5-how-could-masses-emerge-from-the-structure)
