# BrainWeb-to-IXI-Brain-MRI-Denoising-Using-MCDnCNN
The research paper proposed a deep-learning method called Multi-Channel Denoising Convolutional Neural Network (MCDnCNN) to remove Rician noise from 3D MRI images.
# Experiment 2: Brain MRI Denoising Using MCDnCNN

## 1. Project Overview

This experiment investigates cross-dataset brain MRI denoising using a Multi-Channel Denoising Convolutional Neural Network (MCDnCNN)-inspired architecture.

The model is trained using simulated brain MRI images from the **BrainWeb dataset** and evaluated on previously unseen MRI images from the **IXI-Hammersmith dataset**.

The main objective is to investigate whether a model trained on one MRI dataset can successfully remove Rician noise from MRI images belonging to a different dataset while preserving important brain structures.

**Main Research Question:**

Can an MCDnCNN-inspired model trained on BrainWeb MRI images generalize to unseen IXI-Hammersmith MRI images?

---

## 2. Reference Research Paper

**Paper Title:** Denoising of 3D Magnetic Resonance Images with Multi-Channel Residual Learning of Convolutional Neural Network.

**Authors:** Jiang et al. (2018).

Our implementation is inspired by the multi-channel residual learning approach presented in the reference paper.

The paper uses neighbouring MRI slices to provide spatial information and residual learning to estimate noise. Our experiment adapts this approach to investigate BrainWeb-to-IXI cross-dataset generalization.

### Research Paper vs. Our Experiment

| Parameter | Research Paper | Our Experiment |
|---|---|---|
| Main approach | Multi-channel residual learning | MCDnCNN-inspired residual learning |
| Training data | IXI and BrainWeb data | BrainWeb |
| Testing data | IXI and BrainWeb data | Unseen IXI-Hammersmith subjects |
| Noise type | Rician | Rician |
| Model architecture | MCDnCNN | 10-layer CNN |
| Input | Multiple neighbouring slices | 5 neighbouring slices |
| Main objective | MRI denoising | Cross-dataset MRI denoising |

**Our modification:** Instead of reproducing the original paper's complete experimental setup, we use BrainWeb for training and held-out IXI-Hammersmith subjects for independent evaluation.

---

## 3. Dataset Information

### Training Dataset: BrainWeb

BrainWeb provides simulated brain MRI images.

It was used to:
- Obtain clean MRI reference images.
- Generate noisy MRI training inputs.
- Prepare training and validation patches.
- Train the denoising model.

### Testing Dataset: IXI-Hammersmith

The IXI dataset contains brain MRI scans from different subjects.

Dataset inspection:
- Total IXI images inspected: 566
- Total corresponding labels inspected: 566
- Held-out testing subjects: 10

Only the selected 10 held-out subjects were used for the reported independent evaluation.

The purpose of using a separate dataset for testing was to investigate whether the trained model could generalize to MRI images from a different source.

---

## 4. Data Preparation

The experiment used 2D image patches extracted from MRI data.

| Parameter | Configuration |
|---|---:|
| Patch size | 40 × 40 |
| Input channels | 5 |
| Training patches | 11,040 |
| Validation patches | 2,800 |

### Multi-Channel Input

The model uses five neighbouring MRI slices as input.

This provides information from nearby brain slices instead of relying on a single isolated slice.

The network predicts the noise component, which is subtracted from the noisy input to obtain the restored image.

**Residual learning:**

Restored Image = Noisy Image − Predicted Noise

---

## 5. Model Architecture

The experiment uses a 10-layer MCDnCNN-inspired convolutional neural network.

| Component | Configuration |
|---|---|
| Convolutional layers | 10 |
| Hidden filters | 64 |
| Kernel size | 3 × 3 |
| Activation function | ReLU |
| Input channels | 5 |
| Trainable parameters | 298,945 |
| Model output | Predicted noise |

### Model Workflow

1. Receive five neighbouring noisy MRI slices.
2. Extract image features using convolutional layers.
3. Learn the noise patterns using the network.
4. Predict the noise component.
5. Subtract predicted noise from the noisy image.
6. Produce the restored MRI image.

---

## 6. Training Configuration

| Training Parameter | Value |
|---|---:|
| Training dataset | BrainWeb |
| Training patches | 11,040 |
| Validation patches | 2,800 |
| Patch size | 40 × 40 |
| Batch size | 16 |
| Input channels | 5 |
| Epochs | 10 |
| Learning rate | 0.001 |
| Optimizer | Adam |
| Loss function | Mean Squared Error (MSE) |
| Best validation loss | 0.0001209566 |

### Training Loss

Mean Squared Error was used as the loss function to measure the difference between the actual noise and the noise predicted by the model.

The objective of training was to minimize this prediction error.

**Best validation loss achieved: 0.0001209566**

This value represents the best recorded validation loss during training. It should not be interpreted as the final testing error on IXI images.

---

## 7. Testing Configuration

After training, the saved model was evaluated on 10 previously unseen IXI-Hammersmith subjects.

Rician noise was added at four different levels:

- 3%
- 5%
- 7%
- 9%

Total test cases:

10 subjects × 4 noise levels = **40 test cases**

### Testing Procedure

1. Load a clean IXI-Hammersmith MRI volume.
2. Prepare the MRI data using the same preprocessing conventions as the model.
3. Generate Rician noise at the selected noise level.
4. Pass five neighbouring slices to the trained model.
5. Predict the noise component.
6. Subtract predicted noise from the noisy image.
7. Compare the restored image with the clean reference.
8. Calculate evaluation metrics.

---

## 8. Evaluation Metrics

Four metrics were used to evaluate the model.

| Metric | Meaning | Desired Direction |
|---|---|---|
| MSE | Mean Squared Error | Lower is better |
| MAE | Mean Absolute Error | Lower is better |
| PSNR | Peak Signal-to-Noise Ratio | Higher is better |
| SSIM | Structural Similarity Index | Higher is better |

These metrics evaluate pixel-level reconstruction error, image quality and preservation of structural information.

---

## 9. Experimental Results

The following table presents the previously recorded aggregate results for the 10 IXI-Hammersmith test subjects.

### 9.1 MSE Results

| Noise Level | Noisy Input | Restored Output |
|---|---:|---:|
| 3% | 0.000892 | 0.001582 |
| 5% | 0.002446 | 0.001740 |
| 7% | 0.004756 | 0.001973 |
| 9% | 0.007797 | 0.002392 |

**Observation:** MSE worsened at 3% noise but improved at 5%, 7% and 9%.

### 9.2 MAE Results

| Noise Level | Noisy Input | Restored Output |
|---|---:|---:|
| 3% | 0.023830 | 0.030627 |
| 5% | 0.039411 | 0.032343 |
| 7% | 0.054894 | 0.034674 |
| 9% | 0.070243 | 0.038466 |

**Observation:** MAE increased at 3% but decreased at the other three noise levels.

### 9.3 PSNR Results

| Noise Level | Noisy Input (dB) | Restored Output (dB) |
|---|---:|---:|
| 3% | 30.4977 | 28.0473 |
| 5% | 26.1155 | 27.6304 |
| 7% | 23.2277 | 27.0757 |
| 9% | 21.0810 | 26.2284 |

**Observation:** PSNR decreased at 3% noise but improved at 5%, 7% and 9%.

### 9.4 SSIM Results

| Noise Level | Noisy Input | Restored Output |
|---|---:|---:|
| 3% | 0.794354 | 0.916043 |
| 5% | 0.710066 | 0.909133 |
| 7% | 0.624537 | 0.744625 |
| 9% | 0.542972 | 0.685993 |

**Observation:** SSIM improved at all four noise levels, indicating improved structural similarity according to this metric.

---

## 10. Results Analysis

### Performance at 3% Noise

At 3% noise:
- SSIM improved from 0.794354 to 0.916043.
- MSE increased from 0.000892 to 0.001582.
- MAE increased from 0.023830 to 0.030627.
- PSNR decreased from 30.4977 dB to 28.0473 dB.

**Interpretation:** The model improved structural similarity but worsened pixel-level reconstruction error and PSNR. Therefore, the model did not achieve an overall improvement at this noise level.

### Performance at 5% Noise

At 5% noise:
- MSE decreased.
- MAE decreased.
- PSNR increased from 26.1155 dB to 27.6304 dB.
- SSIM increased from 0.710066 to 0.909133.

**Interpretation:** The model achieved improvement across all four evaluation metrics.

### Performance at 7% Noise

At 7% noise:
- MSE decreased from 0.004756 to 0.001973.
- MAE decreased from 0.054894 to 0.034674.
- PSNR increased from 23.2277 dB to 27.0757 dB.
- SSIM increased from 0.624537 to 0.744625.

**Interpretation:** The model demonstrated effective noise reduction and improved structural similarity.

### Performance at 9% Noise

At 9% noise:
- MSE decreased from 0.007797 to 0.002392.
- MAE decreased from 0.070243 to 0.038466.
- PSNR increased from 21.0810 dB to 26.2284 dB.
- SSIM increased from 0.542972 to 0.685993.

**Interpretation:** The model achieved its largest PSNR improvement at 9% noise, approximately 5.15 dB.

---

## 11. Major Achievements

The experiment achieved the following:

1. Successfully trained an MCDnCNN-inspired model using BrainWeb MRI data.
2. Implemented a 10-layer convolutional architecture with 298,945 trainable parameters.

