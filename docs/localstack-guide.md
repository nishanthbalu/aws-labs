# 🧪 LocalStack Notes

## 📌 What is LocalStack?
LocalStack is a local AWS emulator that runs inside Docker.

It allows you to:
- test AWS services locally
- avoid AWS costs
- build cloud apps offline

---

## 🚀 Start LocalStack

cd ~/projects/aws-labs/localstack
docker compose up -d


---

## 🔍 Check status


docker ps


---

## 📜 View logs


docker logs localstack


---

## ❌ Common Issues

### 1. Container exits

Fix:

* check docker-compose.yml
* use correct image version

---

### 2. Cannot connect to endpoint

Fix:

* ensure container is running
* port 4566 is open

---

## 🧠 Key Idea

LocalStack = Fake AWS running in Docker



---
