# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s logarithmic growth obstruction for every infinite Sidon sequence

## Original statement

    Must every infinite $B_2$ sequence in the printed sense satisfy
    $$
    \limsup_{k\to\infty}\frac{a_k}{k^2\log k}=+\infty?
    $$

## Source or original work

    Paul Erdős, A Survey of Problems in Combinatorial Number Theory (1980), printed p. 98 (PDF p. 10). Equation (5) and the sentence beginning “Perhaps in (5)”.

## Definitions and assumptions

    Use the definition on printed page 98. The sequence consists of positive integers with $1\le a_1<a_2<\cdots$. All sums of at most two distinct terms must be different for different choices of terms. Thus the sums $a_i+a_j$ with $i<j$ are pairwise distinct and none equals a single term. The empty sum, if included, is zero. Here $\log$ is the natural logarithm and the ratio is taken for integers $k\ge2$. The equality means that for every real $M$ and every integer threshold there is a larger $k$ for which the ratio exceeds $M$.

## Source attribution

Authors: Paul Erdős

Location: Printed p. 98 (PDF p. 10). Equation (5) and the sentence beginning “Perhaps in (5)”.

Paul Erdős asks whether the positive lower bound he states in equation (5) can be strengthened to divergence. O’Bryant’s Corollary 2 provides a positive lower bound for sets with bounded difference multiplicity.

Previous manuscript commit: `96e9bfb33d0f12ea2948603669dbb4d69531d675`

## 中文题名

Erdős 关于无限 Sidon 序列的对数增长障碍

## 中文题面

由原刊定义的每条无限 $B_2$ 序列都必然满足下式吗？
$$
\limsup_{k\to\infty}\frac{a_k}{k^2\log k}=+\infty
$$

## 中文假设

采用印刷第 98 页的定义。数列由正整数组成，且 $1\le a_1<a_2<\cdots$。每种至多选取两个不同项的取法都须给出不同的和。因此，$i<j$ 时的 $a_i+a_j$ 两两不同，且均不等于任何单项。空和若计入，其值为零。 $\log$ 为自然对数，比值取整数 $k\ge2$。上式表示对任意实数 $M$ 和任意整数门槛，总有更大的 $k$ 使比值超过 $M$。

## 中文来源说明

Paul Erdős，《A Survey of Problems in Combinatorial Number Theory》（1980），印刷第 98 页（PDF 第 10 页）。公式 (5) 及以“Perhaps in (5)”开头的句子。

## Mathematical value

The fixed proposition makes divergence along arbitrarily large indices independently testable.

## 中文价值说明

固定可独立证明或否证的命题，检验比值能否在任意大的下标上超过任何常数。
