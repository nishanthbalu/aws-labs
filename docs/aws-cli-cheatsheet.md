# 🚀 Step 1: Create remaining docs files

Go inside your docs folder:

cd ~/projects/aws-labs/docs

---

## 📄 1. Create aws-cli-cheatsheet.md

nano aws-cli-cheatsheet.md


Paste this:

# ☁️ AWS CLI Cheat Sheet (LocalStack)

## 📌 Always use endpoint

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

## 🧠 Tip

Always check:

docker ps


before running AWS commands.



---
