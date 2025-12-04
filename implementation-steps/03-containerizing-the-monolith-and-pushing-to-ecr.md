## 03 – Containerizing the Monolith and Pushing to Amazon ECR

## Goal
Package the monolithic Node.js application into a Docker image and push it to **Amazon ECR** so ECS can use it.

---

## 1. Review Containerized Monolith

```bash
cd ~/environment/2-containerized-monolith
```

Key differences vs `1-no-container`:

* `index.js` is removed (no more Node `cluster`).
* `package.json` entry point is now `server.js`.
* A `Dockerfile` is added.

`Dockerfile` :    

* Uses an Alpine Node base image.
* Sets working directory `/srv`.
* Copies the app files into the image.
* Runs `npm install`.
* Exposes port **3000**.
* Runs `node server.js` as the container command.

---

## 2. Create an ECR Repository for the Monolith

1. **Elastic Container Registry** → **Create repository**.
2. Name: `mb-repo`
3. Visibility: **Private**
4. Create.

---

## 3. Authenticate Docker to ECR

In Cloud9 :

```bash
aws ecr get-login-password --region <REGION> \
| docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
```

Output: `Login Succeeded`.

---

## 4. Build the Monolith Docker Image

```bash
cd ~/environment/2-containerized-monolith

docker build -t mb-repo .
```

---

## 5. Tag the Image for ECR

```bash
docker tag mb-repo:latest <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-repo:latest
```

---

## 6. Push it to ECR

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mb-repo:latest
```

![Architecture](screenshots/3-push-to-ECR.png)
