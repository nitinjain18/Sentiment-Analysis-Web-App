# 📝 Sentiment Analysis Web App

A simple **Flask-based web application** that performs **sentiment analysis** on user-entered text using **TextBlob**.  
It classifies text as **Positive, Negative, or Neutral** and also shows **Polarity** and **Subjectivity** scores.

---

## 🚀 Features
- Classifies text sentiment (Positive / Negative / Neutral)
- Displays **polarity** and **subjectivity** scores
- Clean UI with HTML + CSS
- Built using **Flask** and **TextBlob**

---

## 📂 Project Structure
```
sentiment_app/
│── app.py              # Main Flask app
│── requirements.txt    # Dependencies
│── static/
│   └── style.css       # CSS styling
│── templates/
│   └── index.html      # Frontend HTML
```

---

## ⚡ Installation & Setup

1. Clone this repo or download the zip:
   ```bash
   git clone https://github.com/<your-username>/sentiment_app.git
   cd sentiment_app
   ```

2. (Optional but recommended) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On macOS/Linux
   venv\Scripts\activate      # On Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the Flask app:
   ```bash
   python app.py
   ```

5. Open in your browser:
   ```
   http://127.0.0.1:5000/
   ```

---

## 🖼️ Screenshot (Example)
_Add a screenshot of your app UI here after running it locally!_

---

## 🛠️ Built With
- [Flask](https://flask.palletsprojects.com/) - Web framework
- [TextBlob](https://textblob.readthedocs.io/) - Sentiment analysis

---

## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
