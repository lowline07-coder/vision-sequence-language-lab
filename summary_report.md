# Summary Report: Deep Learning Practical, Set C

## The five tasks and datasets
I built five small, self-contained projects. First, an Artificial Neural Network (ANN) that predicts the cultivar of a wine from 13 chemical measurements, using the Wine Recognition dataset of 178 samples. Second, an OpenCV pipeline on five sample images from scikit-image, covering HSV conversion, red colour masking, erosion and dilation, Sobel edge detection and Haar-cascade face detection. Third, a Convolutional Neural Network (CNN) for handwritten digits, trained on 20,000 MNIST images, tested on 4,000 and compared with a plain ANN. Fourth, a GRU network that forecasts the next day's minimum temperature in Melbourne from the previous 30 days. Fifth, three pre-trained Hugging Face pipelines for fill-mask, question answering and text generation, using short paragraphs about India.

## What was new and what I learned
The most useful new idea for me was how a gated recurrent unit keeps information across a sequence. Its update and reset gates decide what to keep and what to ignore. I also learned that a model should always be compared with a simple baseline. Predicting that tomorrow equals today is already quite accurate, so the GRU's improvement is real but small. In preprocessing, I saw why scalers must be fitted on training data only, and why the order of days must be preserved in a time series.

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

The ANN reached a high accuracy with only 387 parameters, although its test set is very small: one wine is worth about 2.8%. The CNN was more accurate than the dense baseline while using about half as many parameters, but it finished slightly below the suggested 98% to 99%. The face detector found the one front-facing human face in the astronaut image and reported no faces in the other four images. Changing `minNeighbors` from 2 to 8 did not change the result on that clear face. The GRU had a lower error than both the naive baseline and, very slightly, the LSTM. For question answering, correctness was checked by reading each answer. The model is extractive, so it can return a span even when the paragraph holds no answer.

## What I would build next
With more time and compute, I would train the CNN on the full MNIST set with data augmentation and test it on shifted and rotated digits. For forecasting, I would add the day of the year as an input, so the model knows the season directly, and try predicting several days ahead. For the Transformer task, I would build a small study assistant for students: it would retrieve the right passage from course notes, answer from that passage, show the source and say when it does not know. Finally, I would put the ANN and CNN behind a simple web app and record model versions and results, so that experiments can be repeated and compared.
