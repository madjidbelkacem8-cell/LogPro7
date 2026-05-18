from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "LogPro7 is running."

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
    Flask==3.0.3
gunicorn==22.0.0
web: gunicorn main:app --bind 0.0.0.0:$PORT
# LogPro7

Simple Python app for Railway deployment.

    
