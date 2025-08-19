#### Quantum Algorithm (2-Qubit System)

We model the exponential decay with an **Amplitude Damping channel**:

- Parameter:  
  $$ \gamma = 1 - e^{-1} \;\approx\; 0.6321 $$

- Kraus operators:  
  $$
  E_0 = \begin{pmatrix}
  1 & 0 \\
  0 & \sqrt{1-\gamma}
  \end{pmatrix}, \quad
  E_1 = \begin{pmatrix}
  0 & \sqrt{\gamma} \\
  0 & 0
  \end{pmatrix}
  $$

- Stinespring 2-qubit unitary:  
  $$
  U =
  \begin{pmatrix}
  1 & 0 & 0 & 0 \\
  0 & c & s & 0 \\
  0 & -s & c & 0 \\
  0 & 0 & 0 & 1
  \end{pmatrix},
  \quad
  c = e^{-1/2}, \;
  s = \sqrt{1 - e^{-1}}
  $$

- Initial state:  
  $$ |E,S\rangle = |0,1\rangle $$
  Apply \(U\), trace out the environment, and measure the system.

---

**Result (100,000 shots):**

$$ p(S=1) = 0.36931 \;\pm\; 0.00299 \quad (95\% \; \text{CI}) $$

This agrees with the exact value \( e^{-1} \approx 0.3679 \) within statistical error.
