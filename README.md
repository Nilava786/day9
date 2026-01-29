# DevOps Internship – Task 9

## Docker Basics – Containerizing an Application

---

## 🎯 Objective

To understand Docker fundamentals by containerizing a simple application, building a Docker image, running a container, exposing ports, inspecting logs, and performing cleanup.

---

## 🛠 Tools Used

* Docker (Desktop)
* Python 3.9
* Flask

---

## 📁 Project Structure

```
dockertask9/
│── app.py
│── requirements.txt
│── Dockerfile
│── README.md
│── screenshots/
│   └── running-container.png
```

---

## 📌 Step 1: Verify Docker Installation

```bash
docker version
docker info
```

---

## 📌 Step 2: Application Code

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Docker Container 🚀"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### requirements.txt

```
flask
```

---

## 📌 Step 3: Dockerfile

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

---

## 📌 Step 4: Build Docker Image

```bash
docker build -t docker-task-9:1.0 .
```

Verify image:

```bash
docker images
```

---

## 📌 Step 5: Run Docker Container

```bash
docker run -d -p 5000:5000 --name docker-task-container docker-task-9:1.0
```

Check running container:

```bash
docker ps
```

---

## 📌 Step 6: Access the Application

Open browser:

```
http://localhost:5000
```

Output:

```
Hello from Docker Container 🚀
```

---

## 📌 Step 7: Logs & Debugging

```bash
docker logs docker-task-container
```

> Issue faced: Container exited due to `IndentationError` in `app.py`. Fixed by correcting Python indentation and rebuilding the image.

---

## 📌 Step 8: Stop & Cleanup

```bash
docker stop docker-task-container
docker rm docker-task-container
docker rmi docker-task-9:1.0
```

---

## 🧠 Interview Questions (Quick Answers)

**What is Docker?**
Docker is a containerization platform that packages applications and their dependencies into lightweight containers.

**Image vs Container**

* Image: Blueprint/template
* Container: Running instance of an image

**What is a Dockerfile?**
A text file with instructions to build a Docker image.

**Why containers are used?**
Consistency, portability, fast deployment, and isolation.

**How ports are exposed?**
Using `EXPOSE` in Dockerfile and `-p host:container` during `docker run`.

---

## 📸 Deliverables

* Dockerfile ✅
* Running container screenshot ✅
* GitHub repository with README ✅

---

## ✅ Final Outcome

Successfully containerized a Flask application and understood Docker image lifecycle, container execution, port mapping, logging, and debugging.

---

🚀 **Task 9 Completed Successfully**
