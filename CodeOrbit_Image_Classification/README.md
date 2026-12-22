# Image Classification Using a Pretrained Model
**CodeOrbit Tech · AI Internship · Task 3**

## Aim
Classify sample images with a small pretrained model and display the predicted labels.

## How it works
1. Load **MobileNetV2**, a CNN already trained on about 1.2 million ImageNet images (1000 classes).
2. Load each image, convert it to RGB and resize it to 224×224 pixels.
3. Scale the pixel values to the range the model expects (-1 to 1).
4. The model gives a probability for each of the 1000 classes.
5. The top 3 labels are shown for each image, together with the image.

The model is not trained again. It is reused as it is, which is called transfer learning.
It can only name things that are among its 1000 ImageNet classes.

## Dataset
3 small sample images (a dog, a person and a flower).

## Tools
Python, TensorFlow / Keras, NumPy, Matplotlib, Pillow, Google Colab

## How to run
Open `CodeOrbit_Image_Classification.ipynb` in Google Colab and click **Runtime → Run all**.

## Output
![output](img_output1.png)
![output](img_output2.png)

## Learnings
Learned how pretrained models can be reused to classify images without training from scratch, and how images are prepared for a model.
