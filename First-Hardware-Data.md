# Quantum Volume (QV)

Consult [this page](https://github.com/unitaryfund/metriq-gym/wiki/Quantum-Volume-definition) for further information on how we define quantum volume.

| Device | Date | Qubits | Shots | Trials | QV-EPLG | QV-CLOPS | XEB | HOG | Confidence | Pass? |
|---|---|---|---|---|---|---|---|---|---|---|
| ibm-nazca | 2024-11-06 | 5 | 1000 | 10 | 0.1218 | 11834.09 | 0.5222 | 0.6709 | 0.025 | Yes |         
| ibm-nazca | 2024-11-06 | 6 | 1000 | 10 | 0.4835 | 15630.00 | 0.0189 | 0.509 | 0.025 | No |         
| ibm-sherbrooke | 2024-11-05 | 5 | 1000 | 8 | 0.2131 | 13636.44 | 0.3016 | 0.713125 | 0.025 | Yes |         
| ibm-sherbrooke | 2024-11-05 | 6 | 1000 | 8 | 0.2481 | 15902.55 | 0.1807 | 0.5645 | 0.025 | No |         
| ibm-sherbrooke | 2024-11-05 | 7 | 1000 | 8 | 0.3025 | 18108.49 | 0.0803 | 0.54275 | 0.025 | No | 

# Circuit Layer Operation Per Second (CLOPS)

Parameters were set to default values from [qiskit-device-benchmarking](https://github.com/qiskit-community/qiskit-device-benchmarking/tree/main/qiskit_device_benchmarking/clops).

| Device | Date | Qubits | Shots | Trials | Circuit Type | CLOPS |
|---|---|---|---|---|---|---|
| ibm-nazca | 2024-11-12 | 100 | 100 | 1000 | twirled | 29704 |         
| ibm-sherbrooke | 2024-11-12 | 100 | 100 | 1000 | twirled | 28711 |

# Bell State Effective Qubits (BSEQ)

bseq.input.json
```
{
    "benchmark_name": "BSEQ",
    "shots": 1000
}
```
Commit:
[feb06fd](https://github.com/unitaryfund/metriq-gym/commit/feb06fd2698c2ca8a95019f1c6ee096229cc45b8)

Command:
```
python metriq_gym/run.py dispatch bseq.input.json --provider <provider> --device <device> 
```

| provider | device | type | timestamp | output |
|---|---|---|---|---|
| ibm        | ibm_brussels                                         | BSEQ           | 2025-02-26T21:07:07.650854 |**BSEQResult(largest_connected_size=52, fraction_connected=0.4094488188976378)** |
| ibm        | ibm_strasbourg                                       | BSEQ           | 2025-02-26T21:12:42.886197 |**BSEQResult(largest_connected_size=37, fraction_connected=0.29133858267716534)** |
| ibm        | ibm_sherbrooke                                       | BSEQ           | 2025-02-26T21:26:20.717108 | **BSEQResult(largest_connected_size=100, fraction_connected=0.7874015748031497)** |
| aws        | arn:aws:braket:eu-north-1::device/qpu/iqm/Garnet     | BSEQ           | 2025-02-26T21:21:58.614002 | **BSEQResult(largest_connected_size=20, fraction_connected=1.0)** |
| aws        | arn:aws:braket:us-west-1::device/qpu/rigetti/Ankaa-3 | BSEQ           | 2025-02-26T21:24:00.500747 | **BSEQResult(largest_connected_size=6, fraction_connected=0.07317073170731707)** |


[comment]: <> (| Device | EPLG | Mirror-QV | CHSH | CLOPS | Commit-id | Date |)
[comment]: <> (| - | - | - | - | - | - | - |)

