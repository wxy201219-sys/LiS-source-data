# Sulfur conversion and potentiostatic deposition methods

## Raw current traces

The five CSV files contain time in seconds and recorded current in mA for Zn, Co, Fe, Zn-Co and Zn-Fe. The values are exported at the available instrument-record precision, before background subtraction or mass normalization. Use the time column for integration.

## Plateau partitioning

Apply nonincreasing isotonic regression to the discharge voltage. Average capacities at repeated voltage levels and interpolate capacity onto a 1 mV grid. Smooth with a Gaussian kernel (standard deviation 8 mV, truncated at four standard deviations). Locate maxima of -dQ/dV in 1.850–2.169 V and 2.170–2.480 V. Starting at the lower-voltage peak, move toward higher voltage until the signal reaches the intervening minimum plus 25% of the difference between the lower-voltage peak and that minimum. Interpolate capacity at the first downward crossing of this voltage in the original profile. Assign the descending transition to P1.

    P1 = Q_boundary - Q_start
    P2 = Q_end - Q_boundary

For sensitivity checks, combine Gaussian widths of 6, 8 and 10 mV with fractions of 15%, 25% and 35%. A fixed 2.10 V boundary gives a separate comparison.

## Potentiostatic current analysis

Fit fast and slow background components independently on their respective time intervals by unweighted nonlinear least squares. Evaluate both on the original time axis. The fast term estimates capacitive current and the slow term estimates polysulfide conversion. The residual estimates deposition-associated current.

    I_fast(t) = a_fast exp(-k_fast t)
    I_slow(t) = a_slow exp(-k_slow t)
    I_corr(t) = I_raw(t) - I_fast(t) - I_slow(t)

Integrate each component from 400 to 18000 s by the trapezoidal rule. Divide mA s by 3600 for mAh, and by the explicitly chosen mass in grams for specific capacity.

## Early-window fits

For positive dimensionless time x, the two-dimensional (2D) and three-dimensional (3D) instantaneous (I) and progressive (P) basis functions are

    2DI = x exp((1-x^2)/2)
    2DP = x^2 exp(2(1-x^3)/3)
    3DI = sqrt(1.9542/x) (1-exp(-1.2564 x))
    3DP = sqrt(1.2254/x) (1-exp(-2.3367 x^2))

Compare the six distinct pairs over 400 to 5000 s. The selected curves use

    I_fit(t) = I_scale [w f1(t/tau) + (1-w) f2((t-delta)/(tau-delta))]
    RMSE = sqrt(mean((I_corr - I_fit)^2))

Here tau is the time scale, delta is a time shift, and w and 1-w are curve weights. The longer-window sensitivity analysis allows empirical attenuation of the 3D contribution by exp(-t/T).

For peak persistence, align each corrected trace at its maximum and divide by the peak current. Measure elapsed time from that maximum to the first subsequent half-height crossing. Peak positions can depend on export precision and background estimation.

## References

- https://doi.org/10.1039/TF9625802200
- https://doi.org/10.1016/0013-4686(83)85163-9
- https://doi.org/10.1039/D4SC02420F
