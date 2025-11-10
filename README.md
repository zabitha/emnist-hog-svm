The purpose of this program is to implement a character classification system using the EMNIST Letters dataset. The goal is to recognize handwritten alphabet letters (A–Z) by extracting meaningful features from grayscale images and applying a machine learning model for classification.

This project uses Histogram of Oriented Gradients (HOG) for feature extraction and Support Vector Machine (SVM) for classification. The HOG technique captures edge and shape information from each image, while the SVM model learns to distinguish between different letter classes based on those features.

To evaluate the model’s performance, the program applies Leave-One-Out Cross-Validation (LOOCV), which is a rigorous method that tests each sample individually. This ensures a reliable accuracy measurement and helps identify potential weaknesses in the classification process.

In summary, this program demonstrates how classical machine learning techniques can be applied to image-based character recognition tasks, and provides a foundation for further exploration in computer vision, pattern recognition, and intelligent systems.
