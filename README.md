# Q-SHIELD
## BB84 Quantum Key Distribution and Eavesdropper Detection Simulator

Q-SHIELD is an educational Python implementation of the BB84 quantum key distribution protocol. It uses Qiskit and Qiskit Aer to simulate quantum-state preparation, measurement, key sifting, eavesdropping and channel noise. It also demonstrates classical key post-processing and a short One-Time Pad (OTP) encryption/decryption example.

The project is a simulator for learning and experimentation. It is not a live quantum communication system or a production-ready QKD implementation.

## Project contents

- `Q-shield/notebooks/bb84 project.ipynb` — main Jupyter notebook containing the implementation, experiments, plots and saved execution outputs.
- `Q-SHIELD_Final_Presentation.pptx` — editable project presentation.
- `Q-SHIELD_Final_Presentation.pdf` — PDF copy of the presentation.
- `requirements.txt` — Python packages used by the notebook.

## What the notebook covers

1. **Alice's bit and basis generation:** creates random binary values and random Z/X basis choices.
2. **Quantum-state encoding:** uses the Pauli-X and Hadamard gates to prepare the BB84 states.
3. **Bob's measurement:** measures each transmitted one-qubit circuit once, using the selected measurement basis.
4. **Basis sifting:** keeps only positions where Alice's and Bob's basis choices match.
5. **Public sample check and QBER:** compares a random sample of sifted bits, calculates the estimated Quantum Bit Error Rate (QBER), and removes disclosed sample bits from the remaining keys.
6. **Security decision:** uses an 11% QBER threshold as the project's educational accept/abort rule.
7. **Eavesdropper simulation:** models Eve's configurable intercept-resend attack, including partial interception.
8. **Repeated attack trials:** runs 20 trials for each Eve interception probability (0%, 25%, 50%, 75% and 100%) and plots mean QBER against the expected trend.
9. **Detection experiments:** studies public sample sizes of 20, 50 and 100 bits, and illustrates the theoretical probability of a full intercept-resend attacker escaping an ideal sample check.
10. **Noise simulation:** applies a 2% depolarizing error to an identity-gate channel marker and a 1% readout error using an Aer noise model.
11. **Channel comparisons:** compares ideal, noisy, attacked, and noisy-plus-attacked sessions.
12. **Transmission-size experiment:** compares full-attack QBER for transmissions of 128, 256, 512 and 1024 qubits, with five trials per size.
13. **Classical post-processing:** demonstrates a Cascade-inspired educational error-reconciliation routine and Toeplitz-hash privacy amplification.
14. **OTP demonstration:** converts a short text message to bits and demonstrates XOR-based encryption and decryption using an available generated key.

## Requirements

- Python 3.14.6 was used in the development environment.
- Qiskit 2.6.3
- Qiskit Aer 0.18.4
- NumPy
- Matplotlib
- Jupyter Notebook / IPykernel

The package list is provided in `requirements.txt`.

## Installation and running the notebook

Open a terminal in the repository's root folder.

### 1. Create and activate a virtual environment (Windows)

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt instead:

```bat
py -3.14 -m venv .venv
.venv\Scripts\activate.bat
```

### 2. Install the dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Q-shield/notebooks/bb84 project.ipynb
```

Run the notebook cells from top to bottom. The notebook in this repository includes saved execution outputs from the project run; re-running cells will produce new random experimental results.

## Important implementation notes and limitations

- The simulator uses Qiskit Aer; it does not send photons through a physical optical channel or execute the protocol on quantum hardware.
- The noise model is simplified. The 2% depolarizing error is attached to an identity gate used as a channel marker, and the readout model uses a 1% symmetric error. It does not model every real communication-channel effect.
- The 11% threshold is the rule specified for this educational project. The notebook's results are finite-sample estimates and can vary with random choices and measurements.
- The error-reconciliation routine is Cascade-inspired and intended for learning; it is not a complete, formally validated Cascade implementation.
- The Toeplitz hashing output-length rule is illustrative. It is not a rigorous finite-key security proof.
- An authenticated classical channel is assumed; the notebook does not implement a complete authentication system.
- The OTP example demonstrates the XOR process. Real OTP security requires a truly random, secret key at least as long as the message and used only once.

## References

- C. H. Bennett and G. Brassard (1984), “Quantum cryptography: Public key distribution and coin tossing,” Proceedings of the IEEE International Conference on Computers, Systems and Signal Processing.
- Qiskit and Qiskit Aer documentation and BB84 / quantum key distribution learning material consulted during development.
- The project handbook supplied for the quantum computing internship.

