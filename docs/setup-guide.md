# ⚙️ AWS Labs Setup Guide (WSL + LocalStack)

## 📌 Overview
This guide explains how to set up a local AWS development environment using:
- WSL2 (Ubuntu)
- Docker Desktop
- AWS CLI
- LocalStack

---

## 🧱 System Requirements
- Windows 10/11
- WSL2 enabled
- Ubuntu installed in WSL
- Docker Desktop installed
- Internet connection

---

## 🐧 Step 1: WSL Setup

Install Ubuntu:

wsl --install -d Ubuntu


Check installed distros:

powershell
wsl -l -v


Open Ubuntu:


wsl -d Ubuntu


---

## 🐳 Step 2: Docker Setup

Enable WSL integration:

* Docker Desktop → Settings → Resources → WSL Integration → Enable Ubuntu

Check Docker:


docker --version
docker ps


---

## 📁 Step 3: Project Setup


mkdir -p ~/projects/aws-labs
cd ~/projects/aws-labs
mkdir backend docs infra localstack scripts tools projects


---

## ☁️ Step 4: AWS CLI Install


sudo apt update
sudo apt install unzip curl -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install

aws --version


---

## 🔐 Step 5: AWS CLI Config (LocalStack mode)


aws configure


Use:

* Access Key: test
* Secret Key: test
* Region: us-east-1
* Output: json

---

## 🚀 Step 6: Start LocalStack


cd ~/projects/aws-labs/localstack
docker compose up -d


Check:


docker ps


---

## 🧪 Step 7: Test S3


aws --endpoint-url=http://localhost:4566 s3 ls


---

## ⚠️ Common Issues

### LocalStack not starting


docker logs localstack


### Docker not working in WSL

Enable WSL integration in Docker Desktop

---

## 🎯 Goal

You now have a local AWS simulation environment.



---

# 📁 2. docs/aws-cli-cheatsheet.md

markdown
# ☁️ AWS CLI Cheat Sheet (LocalStack)

## 📌 Always use LocalStack endpoint

--endpoint-url=http://localhost:4566


---

## 🪣 S3 Commands

### List buckets


aws --endpoint-url=http://localhost:4566 s3 ls


---

### Create bucket


aws --endpoint-url=http://localhost:4566 s3 mb s3://my-bucket


---

### Upload file


aws --endpoint-url=http://localhost:4566 s3 cp file.txt s3://my-bucket/


---

### Download file


aws --endpoint-url=http://localhost:4566 s3 cp s3://my-bucket/file.txt .


---

### List files in bucket


aws --endpoint-url=http://localhost:4566 s3 ls s3://my-bucket/


---

## 🧠 Tips

* Always check docker ps before running commands
* Ensure LocalStack is running on port 4566



---

# 📁 3. docs/localstack-notes.md

markdown
# 🧪 LocalStack Notes

## 📌 What is LocalStack?
LocalStack simulates AWS services locally so you can develop without real AWS.

---

## 🧱 Services Supported
- S3 (storage)
- DynamoDB (database)
- SQS (queue)
- Lambda (functions)

---

## 🚀 Start LocalStack

cd localstack
docker compose up -d


---

## 🔍 Check status


docker ps


---

## 📜 Logs


docker logs localstack


---

## ❌ Common Issues

### Exit code 55 (License issue)

Fix:

* Use community image:

yaml
image: localstack/localstack:3.0


---

### Cannot connect to endpoint

* LocalStack not running
* Docker stopped

Fix:


docker compose up -d


---

## 🎯 Key Concept

LocalStack = Fake AWS running inside Docker



