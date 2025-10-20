
# Architecture

```
[Data] → [Digital Twin Sim] → [Multi-Agent DRL] → [Coordinator] → [Evaluation]
```
- **Digital Twin**: discrete-step simulators for traffic, energy, water, waste; coupling interfaces.
- **Multi-Agent DRL**: MAPPO/QMIX/DQN with centralized critic; action masking for constraints.
- **Coordinator**: cross-domain budget and constraint management.
- **GNN Encoders**: node/edge features and temporal embeddings.
