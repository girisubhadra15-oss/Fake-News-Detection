#Fake News Detection System
A Machine Learning-based web application that detects whether a news article is **Real or Fake** using Natural Language Processing (NLP) techniques.

## Features
- Predicts whether news is fake or real
- Uses TF-IDF for text feature extraction
- Trained Machine Learning model
- Fast and efficient predictions
- 
## Tech Stack
- Python
- Scikit-learn
- Pandas
- NumPy
- NLP (TF-IDF Vectorizer)

## Project Structure
Fake-News-Detection/ │── app.py      
# Main application file │── model.pkl   
# Trained ML model │── tfidf_text.pkl      
# TF-IDF vectorizer for text │── tfidf_title.pkl    
# TF-IDF vectorizer for title │── requirements.txt   
# Dependencies

## ⚙️ Installation & Setup
git clone https://github.com/girisubhadra15-oss/Fake-News-Detection.git
cd Fake-News-Detection
pip install -r requirements.txt
python app.py

## 📌 Example Output
Input: "Breaking news about economy..."
Output: Fake News

## 🚀 Future Improvements
- Add web UI using Flask/Streamlit
- Deploy on cloud (Render/Streamlit Cloud)
- Improve model accuracy
- Add real-time news API

  ## 👩‍💻 Author
Subhadra Giri
