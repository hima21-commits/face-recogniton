**Face Recognition System**

 **Project Overview**

This project implements a Face Recognition System using Python and OpenCV.
The system identifies and classifies faces from a dataset of images and can also detect unknown individuals.


- Face detection and recognition using images
- Handles multiple persons with labeled dataset
- Identifies unknown faces (Not Enrolled)
- Accuracy evaluation of the model
- Simple and modular implementation

 **Tech Stack**

- Python
- OpenCV (cv2)
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook


 **Project Structure**

Face-Recognition/
│
├── facereg2.ipynb        # Main notebook
├── dataset/              # Image dataset (not uploaded if large)
│   └── faces/
├── README.md             # Project documentation

 **How It Works**
1. Load dataset of face images
2. Assign labels to each person
3. Preprocess images using OpenCV
4. Split dataset into training and testing sets
5. Train the model and perform predictions
6. Evaluate accuracy and display results

 **Results**

- Achieved approximately 52% accuracy
- Successfully classified known faces
- Detected unknown faces as Not Enrolled


