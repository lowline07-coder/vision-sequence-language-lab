# Deep Learning Practical Exam, Set C

Five basic Deep Learning mini-projects in one notebook: `DeepLearning_Practical_Exam_SetC.ipynb`.

## Steps covered
1. **ANN**: wine cultivar classification
2. **OpenCV**: colour spaces, morphology, Sobel edges, Haar face detection
3. **CNN**: MNIST digit recognition, compared with an ANN
4. **RNN**: GRU temperature forecasting, compared with a naive baseline (LSTM bonus)
5. **Transformers**: fill-mask, question answering, text generation
6. **Comparison and reflection**

## Datasets and models
- [Wine Recognition](https://archive.ics.uci.edu/dataset/109/wine) (`sklearn.datasets.load_wine`)
- [scikit-image sample images](https://scikit-image.org/docs/stable/api/skimage.data.html)
- MNIST (`keras.datasets.mnist`, with a [mirror](https://github.com/fgnt/mnist) as fallback)
- [Daily minimum temperatures in Melbourne](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv)
- Hugging Face: [distilbert-base-uncased](https://huggingface.co/distilbert-base-uncased), [distilbert-base-cased-distilled-squad](https://huggingface.co/distilbert-base-cased-distilled-squad), [distilgpt2](https://huggingface.co/distilgpt2)

## How to run
```bash
pip install -r requirements.txt
jupyter notebook DeepLearning_Practical_Exam_SetC.ipynb
```
Choose **Kernel > Restart & Run All**. Internet is needed. Step 5 downloads about 700 MB on the first run; no GPU is required.

Optional: add `my_photo.jpg` to this folder to use your own fifth image in Step 2.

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

## Video
Add your video link here: `PASTE_VIDEO_URL`
