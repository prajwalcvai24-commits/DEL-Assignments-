### 1. Architecture
- **Input**: MFCCs sequence of shape (T, 13).
- **RNN Core**: Vanilla Recurrent Neural Network with a hyperbolic tangent tanh activation, operating directly over time steps t.
- **Head**: Softmax classification layer applied to the last hidden state h_T.

### 2. Gradient Verification Results
- The relative numerical error between finite differences and the analytical gradients is in the range of `~1e-10` to `1e-8`. This confirms the precision and correctness of our manual BPTT formulation.

### 3. Key Observations
- The hidden-state evolution heatmap showcases how the networks retain temporal pattern history as time progresses, stabilizing or expanding its representation values toward T to perform classification.
