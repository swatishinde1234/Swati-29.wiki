1 FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]

 docker build -t my-alpine-app .
docker run my-alpine-app

2  FROM python:3
 WORKDIR /app
 COPY . /app
 RUN pip install flask
 CMD ["python", "app.py"]

 from flask import Flask
app = Flask(__name__)

 @app.route("/")
 def index():
 return "Hello, Web from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0")

 docker build -t flask-app .
 docker run -p 5000:5000 flask-app
