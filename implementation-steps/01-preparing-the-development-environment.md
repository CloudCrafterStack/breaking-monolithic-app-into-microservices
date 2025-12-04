## 01 – Preparing the Development Environment

## Goal 
Set up our development environment in AWS Cloud9 and download the lab project files.

---

## 1. Download Lab Files in Cloud9

In Cloud9 terminal:

```bash
cd ~/environment

curl -s https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/19-lab-mod14-guided-ECS/s3/lab-files-ms-node-js.tar.gz \
| tar -zxv
```

Now three folders are in file explorer:

* `1-no-container/` – Monolith running directly on Node.js
* `2-containerized-monolith/` – Monolith prepared for Docker + ECS
* `3-containerized-microservices/` – Microservices version (users, posts, threads)


