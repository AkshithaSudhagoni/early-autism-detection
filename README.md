**_Early Autism Detection using Machine Learning_**

**_This project detects Autism Spectrum Disorder (ASD) from facial landmarks using MediaPipe and a Random Forest Classifier._**

**_Features_**

- Train & save model (`main.py`)
- Predict from new images (`predict_autism.py`)
- Flask web app with login & history (`app.py`)
- Stores predictions & confidence scores

**_Project Structure_**

- `main.py` → Train and save the model
- `predict_autism.py` → Run predictions on images
- `app.py` → Flask web app
- `autism_model.pkl` → Trained model
- `requirements.txt` → Dependencies

**_Tech Stack_**

- Python, Flask
- scikit-learn (Random Forest)
- MediaPipe (FaceMesh)
- OpenCV, Pandas, NumPy

**_Dataset_**
Dataset: [Early Prediction of Autism Disorder](https://github.com/Abhirambs-08/05_Early-Prediction-of-Autism-Disorder)

**_How to Run_**

```bash
**Clone the repo**
git clone https://github.com/AkshithaSudhagoni/early-autism-detection.git
cd early-autism-detection


**Install dependencies**
pip install -r requirements.txt


**Train model**
python main.py


**Run prediction**
python predict_autism.py


**Launch Flask app**
python app.py


**Open your browser at:**
http://127.0.0.1:5000/


***NOTE:***
- Make sure autism\_model.pkl exists before running predict\_autism.py or app.py.
- Upload clear images with faces for best results.
- Prediction history is saved in prediction\_history.csv.



```
