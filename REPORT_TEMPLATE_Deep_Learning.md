# REPORT — Module 3 · Assignment 3 · Deep Learning Foundations

**Name:** ovad bitton  **ID:** ___  **Date:** 2.8.26
**Chosen option:**B (A · Olist MLP / B · Fashion-MNIST CNN / C · Olist Autoencoder)

> Keep this report in English. A neural net that loses to a simpler model is a finding,
> not a failure. Report it honestly.

---

## 1. Framing
Task and primary metric:

Baseline you are comparing against (for A: your best Assignment-1 model):

---

## 2. Results
|index|model|accuracy|f1|
|---|---|---|---|
|0|simple \(A1\) - SGD Logistic|0\.8363|0\.8364123815835758|
|1|neural net - CNN|0\.9222|0\.9221621588693676|

---

## 3. Guiding questions (graded)
Answer each in 2-5 sentences.

1. **Did DL win?** Did your neural net beat the simpler / cheaper baseline? By how much, and at what cost?
yes, see table above, the computing time is much larger for the nn, the metrics better
2. **Logits / loss.** Which loss did you use and why? What breaks if you apply softmax / sigmoid before it?
nn.CrossEntropyLoss(), it was the AI recommendation
3. **Overfitting.** Read your learning curves. Where do train and val diverge, and what did you do about it?
epoche 7, i just take it as the last resoult, try to deacrease the Dropout but it is still at epoch 7
4. **Learning rate.** Show what happens with a too-large and a too-small LR. Why is it the most important knob?
for too high LR the model does not learn, the losss is quite high, for too small the reasult are same as the mid level LR:
Training with learning rate = 0.1
Epoch 1/3 | Val Loss: 2.3074 | Accuracy: 0.1000
Epoch 2/3 | Val Loss: 2.3058 | Accuracy: 0.1000
Epoch 3/3 | Val Loss: 2.3145 | Accuracy: 0.1000
Training time: 52.58 seconds
Final validation loss: 2.3145

Training with learning rate = 0.001
Epoch 1/3 | Val Loss: 0.2522 | Accuracy: 0.9156
Epoch 2/3 | Val Loss: 0.2527 | Accuracy: 0.9164
Epoch 3/3 | Val Loss: 0.2700 | Accuracy: 0.9145
Training time: 54.02 seconds
Final validation loss: 0.2700

Training with learning rate = 1e-05
Epoch 1/3 | Val Loss: 0.2372 | Accuracy: 0.9213
Epoch 2/3 | Val Loss: 0.2348 | Accuracy: 0.9218
Epoch 3/3 | Val Loss: 0.2351 | Accuracy: 0.9218
Training time: 52.07 seconds
Final validation loss: 0.2351

5. **Regularization.** Which regularizer did you use, and did it actually help (with numbers)?
drop out, the changing in ths parameter does not seems to make a big differnce
6. **Cost / benefit.** Count the cost of the NN (params, training time, interpretability) vs the simple model. Is it justified?
the metrics are better vs the baseline model (see table), much more computing time at the other hand, it does justified for better preforming.
7. **When DL.** For your task, would you deploy DL or the simpler model? Defend it.
the better prefomence justified the use of the cnn in the limit of the computing time.
8. **Monday morning.** What would you monitor in production, and what would trigger a retrain?
In production, monitor model performance, data drift, and prediction confidence. 
Retraining should be triggered when performance drops, data distributions change,
 or sufficient new labeled data is collected.

---

## 4. DL Model Card
Paste the completed DL Model Card from the notebook here.

```

# DL Model Card

## 1. Overview

- Option / task / data:
B/Fashion/FashionMNIST

- Architecture (layers, params):

CNN architecture:

nn.Sequential(
            nn.Conv2d(1, 16, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),

            nn.Conv2d(16, 32, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),

            nn.Flatten(),

            nn.Linear(32 * 7 * 7, 64),
            nn.ReLU(),
            nn.Dropout(0.2),

            nn.Linear(64, num_classes)
        )

Number of trainable parameters: 105,866


## 2. Setup

- Loss and why (logits handling):

nn.CrossEntropyLoss()

The model outputs raw logits. CrossEntropyLoss internally applies the required normalization, therefore no softmax activation is applied before the loss.


- Optimizer, learning rate, regularizer:

# Adam optimizer
optimizer = torch.optim.Adam(
    model.parameters(),
    lr=1e-3
)

Regularizer:
Dropout(0.2) is applied after the hidden fully connected layer to reduce overfitting.


## 3. Performance

- Simpler-model baseline:
SGD Logistic Regression

- Neural-net test metric:

|index|model|accuracy|f1|
|---|---|---|---|
|0|simple (A1) - SGD Logistic|0.8363|0.8364|
|1|neural net - CNN|0.9222|0.9222|

- Did DL win? By how much, at what cost?

The CNN improved accuracy and F1-score by approximately 8.6 percentage points compared with the simpler model.
This improvement comes at the cost of higher computational complexity and longer training time.


## 4. Diagnostics

- Learning curves: where do train and val diverge?

The training and validation curves begin to diverge around epoch 7, indicating the beginning of overfitting.
However, the validation performance remains stable and continues improving slightly.


- Learning-rate sensitivity:

The model was stable with learning rate 0.001.
A larger learning rate (0.1) prevented effective convergence, while a smaller learning rate (1e-5) resulted in slower learning.


## 5. Decision

- Would you deploy DL or the simpler model here? Defend it.

The DL model would be selected because it provides significantly better performance, achieving higher accuracy and F1-score.
The additional computational cost is justified for this image classification task.


- Production: what to monitor, what triggers a retrain.

In production, monitor model performance, data drift, and prediction confidence.
Retraining should be triggered when performance decreases, data distributions change,
or sufficient new labeled data becomes available.


```

---

## 5. Reflection
What surprised you? When, in your mid-term project, would reaching for DL be the right call?
nothing has been suprise me it is a black box, aftermath, the nn could be better for the mid proj. for the performance but not fot the explanabillity
