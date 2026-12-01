# A three-outcome simplex estimate from fixed scalar clocks

Let a reversible source $`A`$ prepare three labels with probabilities $`p=(p_1,p_2,p_3)`$. Each known singleton label defines a success projector for the same source and its inverse. An independent application of the scalar estimator for each projector gives a readout $`X_i\in[0,1]`$ with mean $`p_i`$ and variance $`\kappa_M p_i(1-p_i)`$. These are unconditional marginals of the original source. [Scalar model and estimator](model-and-estimator.md)

## A round assigns part of the mass

Put $`Y=(X_1,X_2,X_3)/3`$ and $`R=1-\sum_iY_i`$. Use fresh source registers in all three scalar runs and choose the remaining estimate $`Z'`$ independently of this round. If $`Z'`$ is simplex-valued and has mean $`p`$, then

```math
Z=Y+RZ'
```

is simplex-valued and has mean $`p/3+(2/3)p=p`$. The scalar outputs make each coordinate of $`Y`$ nonnegative and ensure $`0\le R\le1`$. For instance, the $`M=3`$ clock can give the readouts $`X=(1,1/2,0)`$. With a subsequent one-hot draw $`Z'=(0,0,1)`$, the round returns $`Z=(1/3,1/6,1/2)`$.

One interpretation is to choose a uniform label $`i`$, accept it with probability $`X_i`$, and continue on rejection. The estimator computes all three probabilities of accepting in this round and assigns the remaining mass to $`Z'`$. It averages over the hypothetical uniform choice and acceptance coin.

## A fixed schedule gives a uniform error bound

End the schedule with one direct source sample encoded as a one-hot vector. For precision parameter $`T\ge4`$, take four rounds at each dyadic clock length $`M+1`$, starting at the largest power of two at most $`T`$ and ending at four. For smaller $`T\ge1`$, the final sample alone suffices. Each round takes three scalar blocks, each priced at $`2M+1`$ source or inverse calls, and the final sample takes one call. The total is less than $`48T`$ on every run. [Scalar circuit ledger](circuits-and-resources.md)

The error from the remaining rounds enters this round with coefficient $`R`$, and its cross term with the current error has mean zero by independence and exact unbiasedness. Since $`\mathbb E R^2\le\mathbb E R=2/3`$, four rounds shrink the expected squared contribution of the remaining rounds by at most $`(2/3)^4<1/4`$. At the next shorter clock the scalar variance bound grows by a factor of four. The resulting series converges, giving the covariance bound

```math
\mathrm{Cov}(Z)\preceq\frac{100}{T^2}\bigl(\mathrm{diag}(p)-pp^\mathsf{T}\bigr).
```

For $`p=(1-s,sq,s(1-q))`$, the trace is therefore $`O(s/T^2)`$, uniformly in $`q`$. If a coordinate has zero probability, the corresponding scalar readouts and final one-hot entry are zero almost surely, so the returned vector remains on the correct face. The bounds use exact ideal clocks and an exact algebraic readout. The proof, finite checks, and matching black-box covariance lower bound are in [Quantum-Simplex-Estimation](https://github.com/GoGoKo699/Quantum-Simplex-Estimation/blob/main/science/hard-cap-estimator.md).
