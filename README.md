# Morse Spectral PINN Benchmark

3-seed controlled ablation comparing symmetric Gaussian vs. potential-aware asymmetric Morse envelopes for Spectral PINNs on the 1D Morse potential (n = 0, 1), benchmarked against a 1D Finite-Difference (FD) matrix eigensolver.

## Key Results (3 seeds: 42, 123, 2026)
- Symmetric Gaussian: E0 err 12.4346 ± 7.3428%, E1 err 7.9502 ± 4.9194%, State 1 overlap 0.79834 ± 0.01694
- Asymmetric Morse:   E0 err 0.0029 ± 0.0010%,  E1 err 0.0116 ± 0.0048%,  State 1 overlap 0.99997 ± 0.00001
