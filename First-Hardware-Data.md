# Quantum volume

Consult [this page](https://github.com/unitaryfund/metriq-gym/wiki/Quantum-Volume-definition) for further information on how we define quantum volume.

| Device | Date | Qubits | Shots | Trials | QV-EPLG | QV-CLOPS | XEB | HOG | Confidence | Pass? |
|---|---|---|---|---|---|---|---|---|---|---|
| ibm-nazca | 2024-11-06 | 5 | 1000 | 10 | 0.1218 | 11834.09 | 0.5222 | 0.6709 | 0.025 | Yes |         
| ibm-nazca | 2024-11-06 | 6 | 1000 | 10 | 0.4835 | 15630.00 | 0.0189 | 0.509 | 0.025 | No |         
| ibm-sherbrooke | 2024-11-05 | 5 | 1000 | 8 | 0.2131 | 13636.44 | 0.3016 | 0.713125 | 0.025 | Yes |         
| ibm-sherbrooke | 2024-11-05 | 6 | 1000 | 8 | 0.2481 | 15902.55 | 0.1807 | 0.5645 | 0.025 | No |         
| ibm-sherbrooke | 2024-11-05 | 7 | 1000 | 8 | 0.3025 | 18108.49 | 0.0803 | 0.54275 | 0.025 | No | 

# CLOPS

Parameters were set to default values from [qiskit-device-benchmarking](https://github.com/qiskit-community/qiskit-device-benchmarking/tree/main/qiskit_device_benchmarking/clops).

| Device | Date | Qubits | Shots | Trials | Circuit Type | CLOPS |
|---|---|---|---|---|---|---|
| ibm-nazca | 2024-11-12 | 100 | 100 | 1000 | twirled | 29704 |         
| ibm-sherbrooke | 2024-11-12 | 100 | 100 | 1000 | twirled | 28711 |

# CHSH Bell experiment

Parameters were set to default values from [qiskit-device-benchmarking](https://github.com/qiskit-community/qiskit-device-benchmarking/blob/main/qiskit_device_benchmarking/bench_code/bell/bell_experiment.py).

The closer the values in the "Violation" column are to the theoretical maximum CHSH inequality of $2 \sqrt{2} \approx 2.828427$, the better the benchmark.

| Device | Date | Physical Qubits | Shots | Trials | Readout Error (Qubit-0) | Readout Error (Qubit-1) | Violation |
|---|---|---|---|---|---|---|---|
| ibm-strasbourg | 2024-12-05 | [0, 1] | 300 | 1 | 1.340e-2 | 1.580e-2 | 2.599609375 |       
| ibm-brussels | 2024-12-05 | [0, 1] | 300 | 1 | 1.140e-2 | 1.310e-2 | 2.673828125 |


[comment]: <> (| Device | EPLG | Mirror-QV | CHSH | CLOPS | Commit-id | Date |)
[comment]: <> (| - | - | - | - | - | - | - |)

