# Formal Audit

Formal Audit investigates how algorithms behave in widely used software. Each study pairs Lean 4
proofs about a mathematical model with experiments on specific software versions. The **Results**
links below show which claims Lean checks and which rely on mathematical arguments or measurements
in the paper.

## A missed minimum in SciPy

The function below is a sum of squares. Its unique minimum is zero at the origin.

```python
from scipy.optimize import shgo

def Q(z):
    x, y = z
    return (2*x + 3*y)**2 + 4*y**2

result = shgo(Q, [(-1, 2), (-1, 2)])
print(result.success, round(result.fun, 4), Q((0, 0)))  # True 0.3077 0
```

[SciPy 1.17.0](https://github.com/formal-audit/lean4-scipy-shgo/blob/main/scripts/verification.txt)
reports success with a value near **0.3077**. SHGO restricts its only local search to a box
where $x \geq 1/2$, excluding the origin. Completing the square gives

$$
13Q(x,y) = (13y + 6x)^2 + 16x^2 \geq 4.
$$

The minimum in the box is **4/13**, attained at $(1/2, -3/13)$.
The [Lean proof](https://github.com/formal-audit/lean4-scipy-shgo/blob/e665bb33e53ab14392583700bb826371e8837a28/Shgo/Candidates.lean#L76-L107)
shows that each doubling of the grid resolution in this model divides the minimum over
rational points in the candidate boxes by four.

[SHGO repository](https://github.com/formal-audit/lean4-scipy-shgo) ·
[Paper (PDF)](https://github.com/formal-audit/lean4-scipy-shgo/blob/main/docs/paper/main.pdf) ·
[Results](https://github.com/formal-audit/lean4-scipy-shgo/blob/main/docs/results.md) ·
[Reproduce the experiment](https://github.com/formal-audit/lean4-scipy-shgo/blob/main/scripts/README.md)

## Other findings

| Algorithm | Finding | Evidence |
| --- | --- | --- |
| [NumPy selection](https://github.com/formal-audit/lean4-numpy-introselect) | On descending arrays of distinct keys, the generic kernel uses $\Theta(n)$ comparisons for `median(x)` and $\Theta(n \log n)$ for `quantile(x, 0.5)`. The quantile call asks for the minimum first. | [Paper](https://github.com/formal-audit/lean4-numpy-introselect/blob/main/docs/paper/main.pdf) · [Results](https://github.com/formal-audit/lean4-numpy-introselect/blob/main/docs/results.md) |
| [NumPy PocketFFT](https://github.com/formal-audit/lean4-numpy-fft) | At prime-square lengths, the planner skips a cost comparison. The resulting transform can take $\Theta(n^{3/2})$ arithmetic operations. | [Paper](https://github.com/formal-audit/lean4-numpy-fft/blob/main/docs/paper/main.pdf) · [Results](https://github.com/formal-audit/lean4-numpy-fft/blob/main/docs/results.md) |
| [SciPy Barnard test](https://github.com/formal-audit/lean4-scipy-barnard) | With one success in 50 trials and none in 200, the default search in SciPy 1.17.0 returned a p-value near 0.0461. The exact maximum is about 0.0920, reversing the decision at 5%. | [Paper](https://github.com/formal-audit/lean4-scipy-barnard/blob/main/docs/paper/main.pdf) · [Results](https://github.com/formal-audit/lean4-scipy-barnard/blob/main/docs/results.md) |
| [SciPy Hausdorff distance](https://github.com/formal-audit/lean4-scipy-hausdorff) | For independent samples of $n$ points drawn uniformly from the same square, the expected number of distance tests in the shuffled scan is asymptotic to $n^2/\log n$. | [Paper](https://github.com/formal-audit/lean4-scipy-hausdorff/blob/main/docs/paper/main.pdf) · [Results](https://github.com/formal-audit/lean4-scipy-hausdorff/blob/main/docs/results.md) |
| [Apache Spark quantiles](https://github.com/formal-audit/lean4-spark-approx-quantile) | Balancing the merge tree cut tuple reads by a factor of about 50 in a benchmark on 51,200 integers. The final summary still held 49,166 tuples. | [Paper](https://github.com/formal-audit/lean4-spark-approx-quantile/blob/main/docs/paper/rankmerge_ams.pdf) · [Results](https://github.com/formal-audit/lean4-spark-approx-quantile/blob/main/docs/results.md) |
| [Linux TCP CUBIC](https://github.com/formal-audit/lean4-linux-tcp-cubic) | In a slotted model with equal round-trip times, a head start of three rounds lets one sender sustain about 7.5 times the throughput of the other. | [Paper](https://github.com/formal-audit/lean4-linux-tcp-cubic/blob/main/docs/paper/main.pdf) · [Results](https://github.com/formal-audit/lean4-linux-tcp-cubic/blob/main/docs/results.md) |

Maintained by [The-Anh Vu-Le](https://github.com/vltanh).
