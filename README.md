# Applied Deep Learning Portfolio

Five self-contained projects covering structured data, images, time series and text. Each takes a problem from raw input to an evaluated result, with the aim of understanding why each technique is used rather than chasing record accuracy. All the work is in `DeepLearning_Practical_Exam_SetC.ipynb`.

## 1. Wine cultivar classification (ANN)
**Problem:** identify which of three cultivars a wine comes from, using 13 chemical measurements.

**Approach:** the features have very different ranges, so they are standardised using statistics from the training data only. A small network (16 and 8 ReLU neurons, then a 3-way Softmax) with 387 parameters is trained on a stratified 80/20 split.

**Takeaway:** a very small model works well on clean tabular data. The test set has only 36 wines, so one error moves accuracy by about 2.8%.

## 2. Image processing and face detection (OpenCV)
**Problem:** explore what classical computer vision can do without training a model.

**Approach:** five images are converted to HSV, where a colour is easier to isolate than in BGR. A red mask is cleaned with erosion and dilation, Sobel filters pick out edges, and a pre-trained Haar cascade looks for front-facing faces. Processed images are saved in `outputs/`.

**Takeaway:** these methods are fast and easy to interpret, but their settings depend on the image.

## 3. Handwritten digit recognition (CNN against ANN)
**Problem:** classify digits from 0 to 9 using MNIST (20,000 training and 4,000 test images).

**Approach:** a CNN with two convolution and pooling blocks is compared with a fully connected network. Confusion matrices, misclassified digits and first-layer feature maps show how the CNN behaves.

**Takeaway:** by reusing filters across the image, the CNN was more accurate with about half the parameters (56,714 against 109,386).

## 4. Temperature forecasting (GRU)
**Problem:** predict tomorrow's minimum temperature in Melbourne from the previous 30 days.

**Approach:** the data is split in time order, and the scaler is fitted on the earlier 80% only. A 32-unit GRU is compared with a naive forecast (tomorrow equals today) and with an LSTM.

**Takeaway:** the GRU beat the naive forecast only modestly, which shows why a simple baseline matters.

## 5. Language tasks with Transformers
**Problem:** apply pre-trained language models without further training.

**Approach:** Hugging Face pipelines handle three tasks: DistilBERT predicts masked words, a distilled DistilBERT extracts answers from short paragraphs about India, and DistilGPT-2 continues prompts. The experiments include an unanswerable question, a Hinglish question and two temperature settings.

**What to keep in mind:** extractive QA can return an answer even when the text holds none, and generated text can sound fluent while being wrong.

## Results
<!-- RESULTS START -->
| Step / Topic | Key metric | Result achieved |
|---|---|---|
| ANN | Test accuracy | 97.22% |
| OpenCV | Faces detected | 1 |
| CNN | Test accuracy | 97.45% (ANN 95.12%) |
| RNN | Test RMSE | 2.36 °C (naive 2.49 °C) |
| Transformer | QA accuracy (checked) | Not run yet |
<!-- RESULTS END -->

## Datasets and models
- [Wine Recognition](https://archive.ics.uci.edu/dataset/109/wine)
- [scikit-image sample images](https://scikit-image.org/docs/stable/api/skimage.data.html)
- [MNIST](https://github.com/fgnt/mnist)
- [Daily minimum temperatures in Melbourne](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv)
- [distilbert-base-uncased](https://huggingface.co/distilbert-base-uncased), [distilbert-base-cased-distilled-squad](https://huggingface.co/distilbert-base-cased-distilled-squad), [distilgpt2](https://huggingface.co/distilgpt2)

## Tools
Python, TensorFlow/Keras, OpenCV, scikit-learn, scikit-image, Hugging Face Transformers, pandas, Matplotlib and seaborn.
