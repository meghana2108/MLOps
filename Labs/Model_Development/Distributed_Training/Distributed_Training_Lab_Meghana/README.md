# Distributed Training Lab (MultiWorkerMirroredStrategy) — Meghana

Multi-worker distributed training with TensorFlow/Keras, simulated with 2 workers on one Colab machine.

## Changes from the original lab
1. **Dataset:** MNIST → Fashion-MNIST (harder, clothing images).
2. **Model:** added MaxPooling2D and Dropout(0.2).
3. **Optimizer:** SGD → Adam (lr=0.001).
4. **Input layer:** `InputLayer(input_shape=...)` → `tf.keras.Input(shape=...)` (fixes deprecation warning).
5. **Sharding:** set auto-shard policy to DATA explicitly (removes the auto-shard warning in worker logs).
6. **Keras version fix:** set `TF_USE_LEGACY_KERAS=1` and installed `tf_keras`, because Keras 3 throws a `PerReplica` ValueError with MultiWorkerMirroredStrategy.

## Results (3 epochs, 70 steps each)
| Setup | Final accuracy | Time per step |
|---|---|---|
| Single worker | 81.41% | ~20 ms |
| 2 workers | 84.97% | ~129–153 ms |

Both workers' logs show the same epochs, confirming they trained one shared model.
Multi-worker was slower because both workers ran on the same machine, so the sync overhead outweighs any gain. On separate machines, this strategy would speed up training.

## Files
- `C3W3_Colab_Lab1_Distributed_Training.ipynb` — notebook with outputs
- `mnist.py` — dataset and model
- `main.py` — script each worker runs
