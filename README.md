# Neural Style Transfer: Applying Artistic Style to an Image

## 🎨 Project Overview
This project demonstrates **Neural Style Transfer (NST)** — a deep learning technique that applies the artistic style of one image (e.g., a famous painting) to the **content** of another image (e.g., a photograph).  
It uses a pretrained **TensorFlow Hub model** for fast and efficient style transfer.

---

## 🧠 Objective
To generate a new image that preserves the **content** of a target image while adopting the **style** of another image using deep neural networks.

---

## ⚙️ Technologies Used
- **Python**
- **TensorFlow 2.x**
- **TensorFlow Hub**
- **Keras**
- **Matplotlib**
- **Google Colab**

---

## 🖼️ Input Images
- **Content Image:** The photo or image whose structure/content is to be preserved.  
- **Style Image:** The artwork or painting whose color and texture will be applied to the content image.

**Sample Images Used**
- Content: [Golden Gate Bridge](https://upload.wikimedia.org/wikipedia/commons/2/2f/Golden_Gate_Bridge%2C_SF_%28cropped%29.jpg)  
- Style: [Starry Night – Van Gogh](https://upload.wikimedia.org/wikipedia/commons/e/ea/Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg)

---

## Model Used
Model: [`magenta/arbitrary-image-stylization-v1-256`](https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1-256/2)  
This TensorFlow Hub model applies arbitrary artistic styles to any given image pair efficiently.

---

##  How to Run
1. Open the provided **Colab notebook** in Google Colab.
2. Run all cells (`Runtime → Run all`).
3. Upload two images when prompted:
   - First: *Content image* (photo)
   - Second: *Style image* (painting)
4. The notebook will generate and display the stylized image.

The stylized image is automatically saved as **`stylized-result.jpg`** in your Colab environment.

---

## Results
The output image combines the **content** of the first image and the **artistic style** of the second image.  
Example Output: A *Golden Gate Bridge* styled with *Van Gogh’s Starry Night* textures and colors.

---

## 🏁 Conclusion
Neural Style Transfer showcases the power of **convolutional neural networks (CNNs)** in separating and recombining visual content and style.  
It’s widely used in **digital art**, **AI-based creativity**, and **image processing applications**.

---

##  Author
**yash tondlekar**  
Final Year – B.Tech Electronics & Telecommunication Engineering  
Dr. Babasaheb Ambedkar Technological University, Lonere  
